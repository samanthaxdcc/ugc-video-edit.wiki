# ugc-video-edit
A Claude skill that turns a long raw talking-head recording into a short, polished,
captioned vertical video.
Point it at a phone or camera recording of someone talking to the lens. It removes the
silences, the false starts and the moments they glance at their script, matches the
framing shot to shot so the jump cuts read clean, and adds word-level captions, data
cards, and labels anchored to the speaker's gestures.
Built and refined on a run of finance-education shorts. A 3-minute raw take typically
lands at 45–60 seconds finished.
## Where to start
* [[Getting Started]] — install, dependencies, first run
* [[Pipeline]] — the eleven stages, with commands
* [[Lessons Learned]] — the rules that matter most, and why
* [[Scripts Reference]] — what each CLI tool does
* [[Graphics and Branding]] — cards, gesture labels, palette
* [[Thumbnails]] — cover images, and the TikTok caveat
* [[Filming Guide]] — how to shoot so the edit is easier
* [[Compliance Notes]] — for regulated content
## What it produces
For each input video:
an edited .mp4, 1080x1920, mastered to about -14 LUFS
a .ass caption file you can edit and re-burn
a cut list mapping every kept segment back to source timecode
## Design principle
Every automated check in this pipeline is a filter, not a verdict. Gaze detection,
hand tracking and face measurement narrow down where to look — a human still looks at
the contact sheets before the render goes out. The steps that skip that review are the
steps that produce the mistakes catalogued in [[Lessons Learned]].