All under scripts/. Each is a standalone CLI tool.
## [asr.py](http://asr.py/)
`asr.py AUDIO.wav OUT.json [--model DIR]`
​
Word-level transcription with timestamps. Word ends are extended slightly toward the
next word start so captions don't flicker. Run it twice per project — once on the
source, once on the cut.
## [cuts.py](http://cuts.py/)
`cuts.py AUDIO.wav WORDS.json OUT.json [--pad-in .06] [--pad-out .03] [--th -41] [--merge .40]`
​
Energy VAD to speech segments, then extends each segment to cover every transcribed
word. Prints the transcript per segment so you can spot retakes.
## [energy.py](http://energy.py/)
`energy.py AUDIO.wav START END [--step .04]`
​
dB profile over a window. Use before every tail trim to see where speech actually ends.
## gaze_strips.py
`gaze_strips.py SRC.mp4 SEGS.json OUTDIR [--crop W:H:X:Y]`
​
Contact sheets — heads.jpg and tails.jpg — of the first and last half-second of
every segment. Adjust --crop to frame the face for the shot you're working on.
## [facepos.py](http://facepos.py/)
`facepos.py SRC.mp4 SEGS.json OUT.json`
​
Median face centre and width per segment, sampled at 5 fps. Prints the ranges you need
to pick a zoom.
## [handtrack.py](http://handtrack.py/)
`handtrack.py CUT.mp4 [--from 0] [--to 9e9] [--fps 5] [--window]`
​
Isolates the hand as a skin-tone blob separate from the face mass and reports its
topmost point — the fingertip. With --window, reports when the hand enters and leaves
instead, for timing labels.
If the hand merges with the face mass the tool says so; restrict the search region or
fall back to visual inspection against a pixel grid.
## render_cut.py
`render_cut.py SRC.mp4 SEGS.json FACEPOS.json WORKDIR --zoom 1.12 [--screen-y .465] [--delogo x:y:w:h]`
​
Cuts to segments, one zoom throughout, per-shot crop offsets for framing match. Applies
delogo, a mild grade, light sharpening, and short audio fades at each join to prevent
clicks. Concatenates to cut.mp4.
## [thumbnail.py](http://thumbnail.py/)
`thumbnail.py FRAME.png OUT.jpg --lines "A|B|C" [--kicker TEXT] [--accent 2] [--brand ...] [--logo ...]`
​
Branded cover image with a gradient scrim, heavy text outline, accent line and wordmark.
## [verify.py](http://verify.py/)
`verify.py FINAL.mp4 WORKDIR NSEGS`
​
Rebuilds cut times from the segment files and grabs the frame before and after every cut from the finished render. Look at bounds.jpg before delivering.