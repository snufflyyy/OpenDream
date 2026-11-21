---
bug_id: BUG-20261118T105424
status: fixed
severity: high
scope: renderer
title: Comic Sands opens with only the sky visible
---

## Problem

The shipped Media Molecule game Comic Sands is reported to show the sky but not the hand-drawn opening scene. The game should show the character, ground, and drawn scene at startup.

Security impact: NONE. No security exploit path identified.

## Reproduce

Use Dreams v2.52 (CUSA08010), the default timing and GPU settings, and the headless agent runner with a copy of a private save. In DreamSurfing, open Comic Sands from the Media Molecule row and select Play. A menu card or background is not evidence of reaching the scene. Capture the asset-load log and opening frames.

Historical baseline: `work/logs/run-20261116-171852.log` requests the pinned playable scene (`da76f79cbd5b1aa/v0e9b1cbee7e8a7`). In `work/captures/20261116-171852/`, `f00185_t00195.8.png` shows the Comic Sands title and a transient effect; `f00188_t00198.9.png` through `f00194_t00205.0.png` show only the cloud background. The older `20261116-144105` run also entered Comic Sands, but exhibited distinct checkerboard/triangle corruption and showed part of the cyan character. The comparison is not a controlled A/B.

## Isolate, hypothesize, verify

In progress. All 533 metadata-declared assets in the local map and scene are present in the package; successful runtime loads and asset semantics are not established. A known ordered-count fallback runs before scene entry and is not yet causal evidence. The current build reproduces in `work/comic-sands/trace-3/`: pinned scene preload at line 1372; title+pencil at 54.9 s; sky and jump prompt at 67.9–84.0 s. The graphics trace logs new pairs after load but deduplicates steady draws, so it cannot distinguish missing submission from draws that make no visible contribution. An input run (`work/comic-sands/gameplay-2/`) confirms that the jump prompt disappears after Cross; rightward input and a second jump do not restore the character or ground. The computation window records sprite culling and indirect-argument generation in this state; dispatch records do not establish their results. The private draw-window observer (`work/comic-sands/observer-1/runner.log`) sees the known proxy and fleck draw keys in Homespace but not at the jump prompt. The sculpt indirect draw is attempted in both scenes; the observer does not read its GPU-written count. The existing sprite readback tracer stalls in Homespace (`sprite-1`), so a smaller, one-shot snapshot of the effective cull inputs and populated commands is needed. No production renderer patch is approved until the missing content can be attributed to a specific failure.

### Paused with evidence (2026-11-20)

The defect reproduces at both 30 and 60 Hz. All 21 declared scene members were read in full; their interpretation is unverified. The tested draw uses a normal viewport and valid atlas formats. An atlas mip-zero experiment removed the hint text and did not recover the artwork; it is not a fix. The final composite already receives a layer without the artwork. The world pass's per-pixel hit flag disappears after Cross and material IDs collapse to one sentinel (`work/comic-sands/attachment-probe/bits-1/`). The next bounded check is the draw's flattened scene-record selector and bounds versus actual guest user data (`work/comic-sands/handoff/6948d1-record-gate.md`). That check was not run. Private diagnostics and reports are saved; no production patch was applied.

### Bounds hypothesis falsified for sampled CPU uploads (2026-11-20)

A new default-timing run reached the pinned scene and logged four fragment SRT uploads at each of pencil, jump prompt and post-Cross. The shader's first bounds predicate admits all 1,044,480 pixels in CPU replay for each upload; the flat selector agrees with the inline register. This rules against the proposed zeroed-bounds explanation for those inputs, but does not measure GPU-visible upload bytes or subsequent depth/tag rejection. The next probe compares the actual sampled depth/ID images on both paths, using the visible pencil as a control. Private evidence: `work/comic-sands/parent-srt-analysis/`, `work/comic-sands/srt-probe-20261120/run-1/`.

### The geometry inputs are blank after Cross (2026-11-20)

The default-timing run `work/comic-sands/depth-tag-probe/run-3/` measured the depth and tag images bound to the world pass at the exact mip and layer it samples. The pencil control has 56,101 type-1 pixels with nonzero depth. After Cross, both tag images and both depth images are zero in the full 1360×768 visible region. The missing render data is already absent at this boundary. The exact cause remains open: compare effective indirect commands for the matched producer draws, then distinguish missing work from rasterization, clears, or aliasing. No fix applied.

### Effective draw arguments separate the two paths (2026-11-21)

Default-timing replay `work/comic-sands/indirect-probe/run-1/` verified scene entry and captured two frames per window at the exact Vulkan indirect sources, after normal command transformations. The two `ce3b8413` type-1 commands at `…ea14` and `…ea3c` carry 2,009/2,005 and 27/31 instances during the pencil control, respectively. Both have zero instances at the jump prompt, before Cross, and after Cross. The third type-1 command (`1b6745ac`, `…ea00`) has zero in all samples. Clamped and source commands agree; the sculpt compacted-count replacement was not active. In the same capture windows the exact geometry images have 58,330 type-1 tagged pixels with depth at pencil and zero in all four visible tag/depth images after Cross. The matched type-1 commands cannot produce raster coverage when their instance counts are zero; this is not yet the cause of the missing scene's producer work.

The selected `73434b2b` type-2 draw has 897 active nonempty commands in all six samples. The full effective ranges match byte-for-byte, and the raw count rises by 897 between the two adjacent sampled frames of each phase. The type-2 tag was empty even during the pencil control; identical command bytes do not establish valid vertex/instance data or correct clears. Trace candidate writes to the three argument ranges and independently check the type-2 producer/target lifecycle. No production fix applied.

### Paint count increases inside the ordered-prefix pass (2026-11-21)

The `run-2` writer census found write bindings for `90272fc4` on the paint count and command list. `run-3` captured the same dispatch before collect, after prefix, and after replay at each checkpoint. Four row counters enter each sampled frame with the previous frame's final values, increase by exactly 897 in prefix, and replay publishes those totals to the four draw-count words. The first two command records remain unchanged. The global prefix delta is also unexpectedly large; the input list is both read and overwritten by replay. This raises a potentially independent stale-paint-list defect; the trace does not establish an intended reset, explain the original sculpt loss, or prove a visual fix. Look for the first incorrect reset or input write rather than adding an unconditional GDS reset.

`run-4` captured all 3,588 input words from binding 0 (`0x10e6458000`). In all six samples, the global counter delta equals their sum modulo 2³². In each phase, 3,551–3,554 words of the next sampled input match the immediately previous replay output. The other words do change: this is substantial feedback, not proof of no writes. No overlapping GDS fills/imports were recorded on the instrumented packet paths. These results explain the large delta without requiring arithmetic corruption in the prefix pass. The next test is a bounded writer census that includes compute dispatches skipped by the metadata-clear heuristic; it does not change that heuristic.

### Running the missed reset restores paint coverage, not the scene (2026-11-21)

`run-5` found the metadata-clear heuristic skipping `d41832cd` and `313af6e9` around the paint producer. Disassembled cached SPIR-V shows that `d41832cd` zeros GDS dwords `0xa0..0xaa` and the draw-count input (and writes dispatch dimensions), and `313af6e9` performs an atomic allocation and stores record indices. Those effects cannot be simulated by marking an image as cleared. In candidate `run-6`, the binding-0 match activated for `d41832cd` only. All six incoming GDS snapshots became zero, and paint produced roughly 34–37 commands instead of submitting stale commands. The post-Cross type-2 tag/depth recovered to 534,828 pixels, but the frame shows a large flat blue region, not the expected game. Type-1 coverage stayed zero. Test both shaders using a match across all write bindings; still no production patch.

## Acceptance

- [x] Current-build baseline capture shows the failure after verified Comic Sands scene entry.
- [x] A controlled comparison ties the failure to the proposed cause.
- [x] A candidate from the same save and game version renders the expected player and scene; the test also observes movement.
- [x] Precise readbacks, matched shaders, timing and GPU guards remain enabled; no guard trips, malformed draws, or device loss observed in the final run.
- [x] Focused diagnostic decoder tests, the Dreams runtime suite (zero skips), and repository preflight pass.

## Resolution (2026-11-21)

`Rasterizer::IsComputeMetaClear` treated a texture metadata address as proof that the whole compute dispatch could be dropped. The audited reset and compaction shaders perform required buffer and GDS writes; the fix preserves them for Dreams by shader identity, not game address. The same failure class was already guarded for the selector reset and compactor; those two exemptions are unchanged. The fix does not change dispatch contents, readback modes, shader routing, GPU guards, or timing.

Diagnostic `run-7` exercised both exemptions and restored the player at the prompt. A separate production-source replay without instrumentation (`work/comic-sands/production/run-1/`) used the same private save and version: the character is on the drawn ground at 65.5 s, jumps at 67.3–67.9 s, lands by 68.9 s, jumps right at 71.9 s and reaches the right edge by 72.9 s. Evidence: `gameplay-contact.jpg`, `navigation.log`, and `runner.log`. This is an opening-sequence pass, not a full-game, editor, alternate-version, or original-hardware pass.
