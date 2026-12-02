# Hugging Face Transformers — SAM3 Training Loss

Implemented end-to-end supervised training loss support for **SAM3** (`Sam3Model`) and **SAM3 LiteText** (`Sam3LiteTextModel`) inside `huggingface/transformers`, turning both from inference-only models into trainable ones.

> **Pull Request:** [huggingface/transformers#46623 — Made SAM3 to return loss in outputs](https://github.com/huggingface/transformers/pull/46623) *(In Review)* · **Issue:** [#42659 — SAM3 Loss](https://github.com/huggingface/transformers/issues/42659) · **Scope:** `10 files`

---

## What SAM3 actually is (and why its loss is weird)

If you've used SAM 1 or SAM 2, you click a point or draw a box on one object and it segments that single instance. **SAM 3** (*Segment Anything with Concepts*, Meta AI) does **Promptable Concept Segmentation**—you give it a concept prompt like *"yellow school bus"* or an image exemplar, and it finds and segments **every** matching instance in the image.

Under the hood, SAM3 is a **DETR-style detector + mask decoder**:
- A transformer decoder outputs a fixed set of `Q` object queries, each predicting a bounding box, a binary match logit (*"does this query match the prompt?"*), and a segmentation mask.
- **SAM3 LiteText** (`Sam3LiteTextModel`) keeps the same vision backbone and DETR decoder, just swapping out the CLIP text encoder for a lighter MobileCLIP text encoder.
- On top of the queries, SAM3 adds a **global presence head** (`presence_logits`). In normal DETR, queries try to figure out both *"is this concept even in the image?"* and *"where is it?"* at once, which leads to hallucinations on negative prompts. SAM3 splits those two jobs: the presence head predicts at the image level whether the concept exists at all, while queries focus on localizing instances when it does.

---

## The gap I picked up from Issue #42659

When SAM3 landed in `transformers` (`#42659`), both `Sam3Model` and `Sam3LiteTextModel` were **inference-only**:
- `forward()` didn't take `labels`, and `Sam3ImageSegmentationOutput` didn't expose `loss`, `loss_dict`, or `auxiliary_outputs`.
- Even Hugging Face's inherited `test_training` test was **silently skipping `Sam3Model`** because the model is listed in `MODEL_MAPPING_NAMES`, so CI would happily pass even with zero training support.

That meant nobody could fine-tune SAM3 inside `transformers` or pass it to `Trainer`.

---

## How it's wired into `transformers`

Models in `transformers` don't hardcode loss math inside `modeling_*.py`. Everything goes through `LOSS_MAPPING` in `src/transformers/loss/loss_utils.py`, which automatically binds `self.loss_function` on matching `PreTrainedModel` subclasses:

```python
# src/transformers/loss/loss_utils.py
LOSS_MAPPING = {
    ...
    "Sam3Model": Sam3ForObjectDetectionLoss,
    "Sam3LiteTextModel": Sam3ForObjectDetectionLoss,
}
```

Across the **10 changed files**:
- **`src/transformers/loss/loss_sam3.py` (`382` lines) + `loss_utils.py`:** `Sam3HungarianMatcher`, `Sam3Loss`, and `Sam3ForObjectDetectionLoss`.
- **Models & configs:** Wired `labels` and `self.loss_function(...)` into `modeling_sam3.py` and `modular_sam3_lite_text.py` (which generates `modeling_sam3_lite_text.py` and `configuration_sam3_lite_text.py`), exposed the matcher/loss coefficients on `Sam3Config` / `Sam3LiteTextConfig`, and registered them in `utils/check_config_attributes.py`.
- **Tests:** Overrode `test_training` in both `test_modeling_sam3.py` and `test_modeling_sam3_lite_text.py` (and checked `return_dict=False` tuple output for `Trainer`), plus added auxiliary-loss, mixed-mask/0-box, NaN-matcher, and Meta-reference parity tests in `test_modeling_sam3.py`.

---

## Inside `loss_sam3.py`: how the loss works

Because a DETR decoder emits `Q` unordered queries (usually far more than the ground-truth objects in an image), computing loss takes **two steps**: 1-to-1 bipartite matching first, then supervising the matched pairs and the presence head.

### 1. Binary Hungarian Matching (`Sam3HungarianMatcher`)
Unlike standard COCO DETR (which runs multi-class softmax across 80 classes), SAM3's query logits are **binary**—each query either matches the prompt or it doesn't. The matcher builds a cost matrix for every `(query, ground_truth_box)` pair using focal binary classification cost, L1 box distance, and GIoU cost, then solves optimal 1-to-1 assignment on CPU with `scipy.optimize.linear_sum_assignment`.

```python
# src/transformers/loss/loss_sam3.py — Sam3HungarianMatcher.forward()
out_prob = out_logits.sigmoid()
log_out_prob = F.logsigmoid(out_logits)
log_one_minus_out_prob = F.logsigmoid(-out_logits)
cost_class = (
    -self.alpha * (1 - out_prob) ** self.gamma * log_out_prob
    + (1 - self.alpha) * out_prob**self.gamma * log_one_minus_out_prob
)
cost_class = cost_class.unsqueeze(-1).expand(-1, target_bbox.shape[0])

cost_bbox = torch.cdist(out_bbox, target_bbox, p=1)
cost_giou = -generalized_box_iou(
    center_to_corners_format(out_bbox), center_to_corners_format(target_bbox)
)

cost_matrix = self.bbox_cost * cost_bbox + self.class_cost * cost_class + self.giou_cost * cost_giou
max_value = torch.finfo(cost_matrix.dtype).max
cost_matrix = torch.nan_to_num(cost_matrix, nan=max_value, posinf=max_value, neginf=max_value)
```

That `torch.nan_to_num` guard right before `linear_sum_assignment` matters specifically for **fp16 mixed-precision training (`GradScaler`)**. If an early unstable step produces a `NaN` or `Inf` logit, SciPy's solver on CPU throws a `ValueError` and hard-crashes the training job *before* `GradScaler` can catch the non-finite gradients, skip the optimizer step, and back off the loss scale.

### 2. IoU-Adaptive Binary Cross-Entropy (`loss_ce`)
Instead of supervising every matched query with a hard `1.0` label, SAM3 uses **IoU-Adaptive BCE** (`IABCEMdetr`). Each matched query gets a soft target blending its predicted probability and its actual box IoU with the ground truth:

`t = prob^alpha * iou^(1 - alpha)` (clamped at `>= 0.01`, detached).

Queries with sloppy boxes get softer targets; tight boxes get pushed higher. Unmatched queries get a focal negative weight (`prob^gamma`).

```python
# src/transformers/loss/loss_sam3.py — Sam3Loss.loss_ce()
if len(idx[0]) > 0:
    src_boxes_xyxy = center_to_corners_format(outputs["pred_boxes"][idx])
    target_boxes = torch.cat([t["boxes"][i] for t, (_, i) in zip(targets, indices)], dim=0)
    target_boxes_xyxy = center_to_corners_format(target_boxes)
    iou_mat, _ = box_iou(src_boxes_xyxy, target_boxes_xyxy)
    iou = torch.nan_to_num(torch.diag(iou_mat), nan=0.0)
    t = prob[idx] ** self.ce_alpha * iou.to(prob.dtype) ** (1 - self.ce_alpha)
    t = torch.clamp(t, min=0.01).detach()
    positive_target[idx] = t.to(positive_target.dtype)

loss_bce = F.binary_cross_entropy_with_logits(src_logits, positive_target, reduction="none")
loss_bce = loss_bce * target_classes * self.ce_pos_weight
loss_bce = loss_bce + F.binary_cross_entropy_with_logits(src_logits, target_classes, reduction="none") * (
    1 - target_classes
) * (prob**self.ce_gamma)

if self.weight_dict["loss_presence"] > 0:
    keep_loss = torch.tensor(
        [len(t["boxes"]) > 0 for t in targets], dtype=loss_bce.dtype, device=loss_bce.device
    ).unsqueeze(-1)
    loss_bce = loss_bce * keep_loss
```

That `keep_loss` mask at the end ties directly back to SAM3's decoupled presence head: when an image is a **negative prompt** (`0` ground-truth boxes), `loss_presence` owns the image-level penalty, and `loss_ce` masks that image out so the object queries aren't double-penalized.

### 3. Presence, Box, Mask, and Auxiliary Losses
`Sam3Loss.forward()` combines all six weighted loss terms (`ce=20`, `bbox=5`, `giou=2`, `mask=200`, `dice=10`, `presence=20`):

- **`loss_presence`:** Image-level `sigmoid_focal_loss` on `presence_logits` predicting whether at least one matching object exists (`len(t["boxes"]) > 0`).
- **`loss_boxes`:** L1 + GIoU loss on matched boxes, normalized by `num_boxes` (`dist.all_reduce`-averaged across DDP ranks and clamped to `min=1`).
- **`loss_masks`:** `sigmoid_focal_loss` + `dice_loss` on matched masks, bilinearly resizing predicted mask logits to match ground-truth resolution. Supports detection-only batches (`masks` omitted) and partial mask validity via `is_valid_mask`.
- **Auxiliary decoder supervision:** When `config.auxiliary_loss = True`, Hungarian matching + `ce`, `boxes`, and `presence` losses run on every intermediate decoder layer (skipping `masks` to keep compute down) and return as `*_aux_i`.

---

## Verification & details from review

- **Parity against Meta's reference SAM3:** Added `test_loss_dict_matches_reference`, verifying all 6 individual loss terms (`loss_ce`, `loss_bbox`, `loss_giou`, `loss_mask`, `loss_dice`, `loss_presence`) and the total loss match `facebookresearch/sam3` within **`atol=1e-5, rtol=1e-5`** on a reference batch.
- **Negative-prompt / empty-box batches:** When a batch has zero ground-truth boxes or zero valid masks, returning a detached `0.0` disconnects those output heads from PyTorch's autograd graph (which breaks DDP with unused-parameter errors). Returning `pred_boxes.sum(dtype=torch.float32) * 0.0` keeps the graph intact with zero gradient while `loss_presence` continues training normally.
- **Actually executing training in CI:** Because `ModelTesterMixin.test_training` skips models in `MODEL_MAPPING_NAMES`, explicitly overriding `test_training` for both `Sam3Model` and `Sam3LiteTextModel` ensures CI runs real backward passes, checks gradients on `presence_head`, and validates the `(loss, ...)` tuple when `return_dict=False` for `Trainer`.
- **Aligned with `transformers` conventions:** Structured the `(loss, loss_dict, auxiliary_outputs)` return contract and `check_config_attributes.py` config allowlist to match Hugging Face's newer DETR-family loss modules (`loss_rf_detr.py`).
