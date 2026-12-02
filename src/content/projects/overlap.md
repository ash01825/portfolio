# OVERLAP

A **full-duplex turn-taking engine** for voice AI agents, built so they stop cutting themselves off mid-sentence every time you breathe, cough, or say *"okay"*.

> **GitHub:** [ash01825/overlap](https://github.com/ash01825/overlap) · **Stack:** Python, AsyncIO, NumPy, Silero VAD (ONNX), Pipecat, LiveKit, WebSockets

---

## Why I built this

I was talking to an AI voice support agent a while back and kept running into the same annoying thing. Every time there was a little background noise from my side, or I just said *"haan"* or *"okay"* while it was explaining something, the agent would immediately **cut itself off mid-word, sit in dead silence for 2–3 seconds, and restart the whole explanation from the beginning**.

That shouldn't happen on a normal phone call. When you talk to a real person and say *"yeah, got it"* while they're speaking, they don't panic and freeze. They keep going.

Once I looked at how most voice agents are wired up, the reason was obvious. Almost every pipeline connects **Voice Activity Detection (VAD) straight to `cancel TTS`**. Any sound from the mic kills the agent's audio immediately before speech-to-text even figures out what was said.

And there's a second problem that shows up when you *do* interrupt an agent. **The LLM generates text way faster than the speaker can read it out loud.** So if the agent generated four sentences and you cut in halfway through the first one, the unspoken rest is already sitting in its conversation history:

```text
LLM generated:  "Your order #4821 arrives tomorrow by 5 PM, and we've also applied your ₹200 credit."
Caller heard:   "Your order #4821 arrives tomorrow—"   (cuts in here)

Naive history:  assistant: "Your order #4821 arrives tomorrow by 5 PM, and we've also applied your ₹200 credit."
OVERLAP slice:  assistant: "Your order #4821 arrives tomorrow …"
```

Without slicing that history, on the next turn the model thinks it already told you about the ₹200 credit when you never heard it. I wanted to fix that turn-taking layer properly instead of building another `STT -> LLM -> TTS` wrapper.

---

## The core idea: duck first, decide later

Instead of treating every mic sound as a hard stop, OVERLAP splits the reaction into two steps:

- **Within `20 ms`:** The moment real speech starts on the mic (after filtering out the agent's own echo and tiny noise blips), OVERLAP doesn't kill the audio. It smoothly **lowers the agent's volume to `30%`**. The caller immediately feels heard instead of talked over, while the agent is still alive.
- **Over the next `~250–300 ms`:** While the audio is ducked, OVERLAP checks partial transcripts coming in from streaming speech-to-text across **English and 10 Indian languages** alongside acoustic signals.
  - If it's a quick acknowledgement like *"haan"*, *"okay"*, *"achha"*, or *"right"*, volume ramps smoothly back to **`100%`** and the agent finishes its sentence without missing a beat.
  - If it's a real interruption like *"wait"*, *"ruko"*, or a new question, the agent **cuts playback right away**, cancels the in-flight LLM and TTS streams, and **trims the LLM's memory down to only the words that actually reached the caller's ears**.
  - **What if streaming STT hasn't returned a partial yet?** Real STT streams often take `250–400 ms` just to emit the first word. If no text has arrived by the decision point, it falls back to how long the user has been speaking and how loud they are compared to the agent's playback—and if an early backchannel turns into a stop word right after, a short recheck window catches it.

![Duck first, then decide](/overlap-duck-then-decide.png)

---

## How it's put together

The main rule I stuck to here was **keeping the audio loop completely away from network calls**. If you wait on a WebSocket or an LLM response inside a `20 ms` audio callback, playback stutters immediately.

So the runtime is split into two paths:

- **The fast path (synchronous, every `20 ms`):** Takes a `20 ms` frame from the mic, runs VAD (Silero) and an echo check, steps the state machine, and adjusts outgoing playback volume inline. **No network I/O, no awaiting anything.**
- **The slow path (async):** Feeds audio to streaming speech-to-text, classifies the overlap as partials arrive, cancels the streaming LLM and text-to-speech when needed, and commits the trimmed turn to conversation history.

![How OVERLAP sits in a voice agent](/overlap-architecture.svg)

All of the decision logic—the **state machine, classifier, multilingual lexicons, echo gating, and history slicing**—lives in plain Python with no sockets, no threads, and an injected clock. Even timers are returned as plain data instead of sleeping in async tasks. That felt like extra work up front, until I had to debug timing races. Being able to **replay them offline in milliseconds** instead of talking into my mic over and over saved me.

When a caller speaks for `4–5 seconds` straight and pauses briefly, total silence makes them think the call dropped—so OVERLAP also pre-synthesizes short *"haan"* / *"right"* clips at session start and plays them from memory with zero LLM calls, tagging outgoing frames so the echo gate ignores them.

STT, LLM, TTS, VAD, and transport all sit behind small interfaces, so it plugs into **Pipecat**, **LiveKit**, or raw **WebSockets** without being tied to one provider.

---

## Problems I ran into (and how I fixed them)

### 1. Buffered audio ignoring volume drops
Early on, even though the code was dropping the volume to `30%` within `20 ms`, you couldn't actually hear the dip until almost half a second later. The output side was pushing too much synthesized audio ahead into the transport buffer. Once **`400 ms` of raw audio** is already queued downstream, changing volume in Python doesn't touch it.

I **capped downstream look-ahead to `60 ms`**. Everything else stays queued inside OVERLAP's own mixer, so volume ramps hit the speaker within one `20 ms` frame and flushing on a real interruption is instant.

### 2. Figuring out what the caller heard without word timestamps (and Indic script slicing)
My first plan for trimming LLM memory was simple: read word-level timestamps from TTS and cut off at the current playback time. In practice, a lot of streaming TTS providers **don't give you word timings at all**, just raw audio chunks.

So I built a fallback that tracks **exact audio samples emitted**, subtracts whatever is still in the output queue plus a calibrated speaker delay measured with a quick loopback ping, and converts that played duration into text using a per-language speaking-rate estimate.

One bug that caught me off guard with Indian languages: slicing strings by Python character count splits Devanagari and other Indic combining marks right in the middle of a glyph:

```python
# Naive char slice splits combining marks (matras/halants) mid-character:
"नमस्ते"[:4]               # -> "नमस्" (orphans the halant '्')

# Grapheme-cluster slicing keeps each visual unit intact, then snaps to a word boundary:
regex.findall(r"\X", "नमस्ते")  # -> ['न', 'म', 'स्ते']
```

Switching the rate estimator and slicer to count **grapheme clusters (`\X`)** fixed that.

### 3. Ghost audio after cancelling, and *"haan... wait"*
Two race conditions showed up once real async streams were wired together:

- **Ghost chunks after cancel:** Even after sending cancel to a streaming TTS socket, chunks already in flight would show up a few milliseconds later and blurt out half a syllable from the dead turn. Giving every turn an **incrementing epoch ID** and dropping anything from an older epoch fixed it cleanly.
- **Changing your mind mid-backchannel:** Sometimes a caller starts with *"haan"* (rightly classified as a backchannel at `~250 ms`) and half a second later keeps going with *"wait, send it to my other address"*. Adding a **short recheck window** after a backchannel verdict lets it escalate straight into a real interrupt if stop words or content tokens show up right after.

---

## What still breaks (trade-offs)

- **Speaking-rate drift:** When a TTS provider doesn't give word timestamps, estimated cutoffs can drift by ~1–2 words if the speaker speeds up or pauses dramatically—still far better than leaking two unspoken sentences into LLM memory.
- **Background side-talk:** The classifier intentionally biases toward treating unclear background chatter as an interruption rather than talking over a real user, which caused the 2 misses on the held-out set.
- **Echo gating isn't full AEC:** Energy/reference gating is a safety net for self-echo; on a loud laptop speaker without headphones or WebRTC AEC, acoustic bleed can still trip VAD.

---

## Testing it out

Across **240 labelled overlaps** in 10 Indian languages + English, the **60-clip held-out split** hit **`58/60` accuracy** at **`~320 ms` p95** decision latency (`0/20` false interrupts on backchannels, `0/20` missed real interruptions).

On the **8 scripted A/B scenarios** comparing a standard stop-on-VAD pipeline against OVERLAP:

| Metric | Standard VAD (`vad = stop`) | OVERLAP |
|---|---:|---:|
| False interrupts on backchannels | **`100%` (`7/7`)** | **`0%` (`0/7`)** |
| Missed real interruptions | `0%` (`0/4`) | `0%` (`0/4`) |
| Median silence gap (`p50`) | `1,450 ms` | **`180 ms`** |

Those numbers are from offline replayed audio rather than a live call-center field study, so I also built a **live browser workbench** where you can switch between standard VAD and OVERLAP mid-conversation and watch both waveforms, the `30%` ducking envelope, and the live LLM history truncation side by side.
