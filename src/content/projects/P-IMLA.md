# P-IMLA (JP-IMLA) — Building an RL Environment from Scratch

Currently building a self-contained, CPU-only **RL coding environment** (in Harbor format) around a recent Bayesian imaging paper that has **no public author code**: [Preconditioned Implicit Midpoint Langevin Sampling for Non-Smooth Bayesian Imaging (`arXiv:2611.09980`)](https://arxiv.org/abs/2611.09980).

The goal is simple: give an AI coding agent the paper spec, the degraded observations, and a blank Python interface, then evaluate whether it can actually implement the sampler from scratch without leaking code, needing a GPU cluster, or gaming the grader.

> **Status:** In Progress · **Prototype:** Verified in pure NumPy on CPU (`~30s/chain` at `256×256`)

---

## Why build an RL environment around this paper

Most paper-reproduction tasks for coding agents fail for boring reasons: either the authors already published a GitHub repo (so the model memorizes or leaks solutions), the task needs 50 GB datasets and multi-hour GPU runs (making RL rollouts painfully slow), or the tests are so loose that an agent can fake its way to a pass.

`2611.09980` is a rare sweet spot:
- **Zero official code anywhere**—checked GitHub and every link in the PDF.
- **Tiny footprint (`< 5 MB`)**—works cleanly on synthetic `64×64` and `256×256` imaging phantoms inside a lightweight CPU Docker container.
- **Hard to fake**—the core algorithm is ~250 lines of non-trivial math (FFT diagonalization, periodic finite differences + exact adjoints, M-norm Moreau smoothing, and 2-block ADMM) where small mistakes silently break either convergence or uncertainty calibration.

---

## The paper problem in plain English

Normally, when you deblur a noisy `256×256` image `y = Ax + ε`, you optimize for a single "best guess" image (MAP). Bayesian imaging goes a step further: it samples from the entire posterior distribution so you get both a sharp reconstruction **and** a per-pixel uncertainty map showing where the model is guessing.

The catch is the math gets ugly fast:
- Gaussian blur kills high frequencies, leaving the smooth data-fit Hessian brutally ill-conditioned (condition number **`4 × 10^5`**).
- Unpreconditioned Langevin samplers (`MYULA`, `SK-ROCK`) crawl—even after `200,000` steps on `256×256`, the chains don't mix.
- If you precondition in Fourier space with an **explicit Euler** step (`P-ULA` / `SP-MYULA`), you fix the conditioning, *but* explicit Euler inflates stationary variance on every whitened mode. Push the step size up and variance explodes (`VR → ∞`); even tuned `SP-MYULA` inflates posterior standard deviation by `~2.8×`.

The paper's fix is replacing explicit Euler with an **implicit midpoint** reflection (`P-IMLA`). Because of a clean algebraic cancellation (Cayley transform), the variance budget stays identically `1.0` for *any* step size while keeping fast mixing.

![P-IMLA 2x2 Sampler Landscape](/pimla-landscape.png)

There are two variants in the paper:
- **`P-IMLA_λ` (Algorithm 1):** Smooths Total Variation in a preconditioned Moreau envelope and solves the inner proximal step with nested Picard (`30` iters) + 2-block ADMM (`50` iters). Clean theoretically, brutal in runtime (**`70 min/chain`** on a high-end GPU).
- **`JP-IMLA`:** Collapses the nested loop into a **single 2-block ADMM** solve on the joint proximal (`12` ADMM steps, `ρ_a = 3.0`). It runs **~60× faster** (`~30s/chain` in pure-CPU NumPy `float32`) while landing within `~0.2–0.6%` SSE of the nested solver—and beats `SP-MYULA` by `3.5×–4.0×` SSE in `100×` fewer steps (`2,000` vs `200,000`).

---

## What I've built & caught so far

Before writing a single line of Docker or grading harness code, I audited all 40 pages of the paper and wrote a full reference prototype in pure NumPy to verify every equation and number on CPU. That caught **three traps** that would have broken a naive environment:

### 1. The `70 min` vs `30s` rollout trap
Running canonical `P-IMLA_λ` at `256×256` takes over an hour even on a GPU, which is unusable for RL rollouts. So the grader splits verification cleanly: test `P-IMLA_λ` (Algorithm 1) at `64×64` plus 1D analytical variance checks (runs in seconds), and run the full `256×256` cross-phantom evaluation on `JP-IMLA` (`~30s/chain` on CPU).

### 2. Smoothed vs. joint target mismatch (`⟨σ̂⟩` and buried constants)
One table in the appendix reports mean pixel std `⟨σ̂⟩ = 1.965` for the **Moreau-smoothed** density, whereas `JP-IMLA` at `256×256` produces `⟨σ̂⟩ ≈ 1.05`. Grading `JP-IMLA` against the smoothed table would fail every correct implementation.

Two other constants turned out to be critical and buried in the appendix: `JP-IMLA` uses ADMM penalty `ρ_a = 3` (not Picard's `200`), and the data-fit term relies on a specific ridge `η = 1e-3` to produce the `4 × 10^5` condition number. Also, tightening ADMM beyond `K = 12` steps (`K = 12 -> 50`) actually *raises* SSE slightly (`1,058 -> 1,110` in my `N = 500` check) because of solver/model error cancellation—so the verifier scores a passing band rather than punishing tighter solves.

### 3. Defeating the "fake white-noise MAP" shortcut
If a verifier only checks reconstruction error (`SSE`), average pixel std (`~1.05`), and chain convergence (`R̂ ≈ 1.0`), an RL agent can cheat easily: write a 20-line deterministic TV-MAP optimizer, then just add `1.05 * N(0, I)` white noise to fake posterior samples.

Here is how we block that cheat: because Gaussian blur crushes high frequencies (`|k|` large) while keeping low frequencies intact, a **real** Bayesian posterior has way higher uncertainty at high frequencies than at low frequencies. White noise is flat across every frequency. Measuring the Fourier-band variance ratio cleanly separates real sampling from fake noise.

---

## Live pure-CPU prototype results

Running the prototype in NumPy on CPU verified every target before packaging the environment:

![Live pure-CPU JP-IMLA prototype on 256x256 Shepp-Logan](/pimla-proto-shepp-logan.png)

- **1D Cayley identity (`δ = 1.8`, `200k` steps):** `P-IMLA` holds variance ratio `1.00018` vs. explicit `P-ULA` blowing up to `10.068` (exact theoretical `1 / (1 - 1.8/2) = 10.0`).
- **`64×64` Shepp–Logan:** `P-IMLA_λ` hits `SSE = 116.46` (`6.9s/chain`) and `JP-IMLA` hits `129.60` (`0.73s/chain`), while explicit `SP-MYULA` (`5,000` steps) inflates covariance trace by **`19.6×`** (`⟨std⟩ = 8.515`).
- **`256×256` `JP-IMLA` (`2,000` steps, `K = 12`):** `SSE = 1,049.45 ± 4.48` on Shepp–Logan (`⟨std⟩ = 1.026`, `max R̂ = 1.0020`, `30.1s/chain`) and `958.33 ± 4.41` on the geometric phantom (`31.7s/chain`).
- **Anti-cheat Fourier signal:** High-frequency variance (`1.4601`) vs. low-frequency variance (`0.0035`) gives a **`415.1×` spectral separation** on Shepp–Logan (`380.2×` on geometric)—making fake-noise MAP shortcuts trivial to catch.

---

## What I'm wiring up right now

With the math and runtime budgets verified, the remaining work is packaging the **Harbor environment** (`python:3.11-slim` + `numpy`, offline, `< 5 MB` pre-baked observations and frozen `SP-MYULA` baselines) and a **3-stage continuous verifier (`[0.0, 1.0]` reward, ~90s total rollout)**:

1. **Stage 1 (`< 5s`):** Smooth `P-IMLA` Cayley variance exactness (`VR ≈ 1.0`) and pathwise contraction under shared noise on hidden parameters.
2. **Stage 2 (`~15s`):** `64×64` `P-IMLA_λ` (Algorithm 1) fidelity check against our reference so agents can't skip implementing the nested Moreau solver.
3. **Stage 3 (`~60–90s`):** Full `256×256` `JP-IMLA` multi-chain benchmark checking SSE improvement over `SP-MYULA`, `R̂ ≤ 1.05`, calibrated posterior spread, and the **`> 100×` Fourier spectral gate**.

Next up: finalizing the oracle `solve.sh`, testing adversarial dummy agents (`SP-MYULA` and `MAP + fake noise`) to confirm they score near `0.0`, and running full coding-agent rollouts against it.
