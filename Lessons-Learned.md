Every rule here came from a rejected attempt. This is the most useful page in the wiki.
## Cutting
* Trailing look-down is the default failure mode. Most speakers drop their eyes within a tenth of a second of finishing a line, sometimes before the last word is out. Pad tails ~0.03 s past the VAD's speech end, not the 0.25 s that feels natural.
* Never trim past the audio. A clipped word is worse than three frames of a glance.
* Check the energy profile before every tail trim.
* Heads need trimming too. A speaker coming up from a script is still looking down for the first few frames. Pad heads ~0.06 s before speech.
* Quiet trailing words get eaten. "that", "at all", "lenders" can sit 5–10 dB above the noise floor. Always extend segments to cover every transcribed word.
* Blinks are not look-aways. One or two frames of closed eyes with forward gaze either side is normal. Cutting them makes the edit uncanny. Only remove sustained glances.
## Framing
* Alternating punch-ins only work when the difference is large. 1.26x against 1.40x reads as two cameras. 1.08x against 1.18x reads as the image breathing, worse than no variation.
* Constant zoom plus position matching is the reliable answer. Speakers drift 40–70 px between takes across a long session, and at a cut that shift is exactly what the eye reads as a jump. Measure the face per segment, give each shot its own crop offset. Then the only thing changing at a cut is expression.
* Drop the per-shot drift when matching. A slow push inside each shot means each segment ends a few pixels off from where the next starts, undoing the match.
* Don't fake a dissolve with a frozen frame. Blending a still over live motion puts two mouths on screen at once. It reads as a glitch, not a transition. Real dissolves need overlapping footage, which cut material doesn't have. Use hard cuts.
* Delogo, don't crop, for camera watermarks. Cropping a corner watermark out forces a minimum zoom near 1.25x and makes everything feel tight. delogo rebuilds the patch from surrounding pixels and is invisible against a flat wall.
## Graphics
* Measure every coordinate. Never estimate. Visual estimates of fingertip position were wrong by 100–200 px on every single attempt, including ones that looked right at a glance. Use `handtrack.py`.
* Time labels to the hand, not the sentence. Hands go up before a clause and stay up after it. A label timed to word boundaries vanishes while the finger is still raised.
* Check collisions with the caption band (roughly y 1440–1620) and with the speaker's own arm path.
* Ordered lists show the correct order, not the spoken order. If the speaker describes step 2 before step 1, a progressive reveal bakes the wrong sequence into the numbering.
* Show the full ordered list instead.
* Redundant graphics are worse than none. A card that only restates the caption adds noise.
## Transcription
* Small errors invert meaning. Seen in production: "is now what hurts you" for "is not what hurts you". Read the transcript for sense.
* Hallucinated stutters. The model sometimes emits a fragment ("Wh— whether") where the audio is at the noise floor. Check the energy before cutting a stumble that may not exist.
* Recurring fixes: brand names, run-together words, spoken numbers to numerals.
## Delivery
Report what was dropped and why. Flag interpretation calls; which take was kept, how an
ambiguous phrase was captioned, which figures need a compliance check, rather than
burying them.