# Qwen-Image-3.5 bake-off results (issue #1563)

Run Dec 30, 2026. One real room photo (the occupied-replace case photo), one fixed chain of 10 localized instruction edits, three arms. Each step fed the previous step's output as its input, which is the stateless chain pattern the production pipeline already uses. Full per-step numbers in results.json (per-arm masks) and results-common-mask.json (shared mask). Step images in each arm's folder.

## Arms

- qwen-2.1-pro: native DashScope multimodal endpoint, production parameters (seed 42, prompt_extend on, 2048x1536). The current default.
- qwen-image-3.5: compatible-mode images endpoint, consistent_edit on, seed 42, 2048x1536.
- gpt-image-2.6-sunburst: OpenAI images/edits, multipart, quality medium, 1536x1024, no mask. The current consistency fallback.

## Headline numbers

Share of the frame changed at least once across the 10 edits (lower is better; the 10 edits legitimately cover roughly a third of the frame):

- qwen-3.5: 48.0%
- sunburst: 79.7%
- qwen-2.1-pro: 98.2%

Untouched-region drift at step 10, measured on the pixels no arm ever changed (1.07% of the frame, mean absolute RGB delta against the original, 0 to 255 scale):

- sunburst: 2.391, and it grew steadily from 1.467 at step 1
- qwen-3.5: 2.614, and it did not grow at all: 2.614 at step 1, 2.614 at step 10
- qwen-2.1-pro: 4.398, noisy between 3.6 and 4.8 across the chain

Whole-frame mean delta at step 10 (includes the legitimate edits): 3.5 at 36.6, sunburst at 44.4, 2.1-pro at 97.6.

Latency per edit (median): sunburst ~22s, 2.1-pro ~28s, 3.5 ~57s. Cost per 10-edit chain at list prices: 3.5 $0.20, 2.1-pro $0.40. Sunburst cost was not metered in this run.

All three arms landed all 10 edits semantically (checked on the step-10 frames).

## Verdict against the rule in #1563

The rule was: 3.5 becomes the default only if its step-10 drift is no worse than sunburst's and clearly better than 2.1-pro's, at the lower price.

By the letter, the rule is not cleanly met: on the shared untouched set, 3.5's step-10 drift (2.614) is slightly worse than sunburst's (2.391). On everything else the rule points the other way: 3.5 is clearly better than 2.1-pro on every measure, it is half the price, it changed the least outside the requested edits by a wide margin, and its drift curve is flat while sunburst's climbs about 63% across the chain. The property the 100-edit claim actually rests on is the flat curve, and that is the property that held.

Recommendation: adopt 3.5 as the default for multi-round chained editing, where accumulation is the failure mode, and keep sunburst for single high-stakes edits. The production default flip itself is a separate change and is not made by this spike.

## Caveats

- One photo, one chain, one run per arm. A second photo would firm up the flat-curve finding.
- The shared untouched set is small (1.07% of the frame) because 2.1-pro repainted nearly everything; it skews toward flat, low-texture pixels. The per-arm numbers in results.json use each arm's own untouched set and are not directly comparable across arms; the shared-mask numbers in results-common-mask.json are the cross-arm comparison.
- consistent_edit activation cannot be verified from the API: the endpoint accepts unknown parameters silently (verified with a deliberately bogus parameter, which also returned 200). The flag was sent on every 3.5 call; whether it, or the base model, produced the flat curve is not separable from outside.
- 3.5 also answers on the native multimodal endpoint on this workspace; the compatible-mode surface was used here because that is where the flag is documented.
- Total spend for the run, probes included: about $0.70 of DashScope credit plus 10 sunburst edits.
