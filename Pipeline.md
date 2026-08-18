Eleven stages. Steps 3 and 4 need a human; the rest are mechanical.
## 1. Transcribe
`python scripts/asr.py wd/audio.wav wd/words.json`
​
Word-level timestamps. Read the printed transcript before going further, you need to
know what's in the take.
## 2. Segment
`python scripts/cuts.py wd/audio.wav wd/words.json wd/segs.json`
​
An energy VAD at -41 dB finds runs of speech, pads each by 0.06 s at the head and
0.03 s at the tail, merges runs closer than 0.4 s, then extends each segment so no ASR
word falls outside one. That last part matters: trailing words are often spoken so
quietly they sit near the noise floor and the VAD drops them.
## 3. Choose takes — human
Edit segs.json by hand. Look for false starts and repeated attempts at the same line.
Keep the most complete version, usually the last one. Watch for two versions of a
closing line, which is common.
Record every drop. Users audit the cut list.
## 4. Check the eyeline — human
`python scripts/gaze_strips.py SRC.mp4 wd/segs.json wd/strips`
​
Open heads.jpg and tails.jpg. Five frames from the first and last half-second of
every segment.
Where the eyes drop at a tail, find where the audio actually ends:
`python scripts/energy.py wd/audio.wav 47.2 47.7`
​
Set the segment end just after speech ends — never before. See [[Lessons Learned]].
## 5. Measure the face
`python scripts/facepos.py SRC.mp4 wd/segs.json wd/facepos.json`
​
Median face centre and width per segment.
## 6. Cut and frame
`python scripts/render_cut.py SRC.mp4 wd/segs.json wd/facepos.json wd \`
  `--zoom 1.12 --delogo 36:282:430:82`
​
One zoom for the whole video. Each shot gets its own crop offset so the face lands in
the same screen position every time.
Choosing the zoom: aim for a face about 500–540 px wide on screen, so
Z ≈ 520 / median_face_width. But Z also has to be large enough that every shot can be
centred — if the speaker drifts a long way left or right, a low zoom leaves no crop
room and the offsets clamp. facepos.py prints the ranges; raise Z until nothing
clamps.
## 7. Re-transcribe the cut
`ffmpeg -y -i wd/cut.mp4 -vn -ac 1 -ar 16000 wd/cut.wav`
`python scripts/asr.py wd/cut.wav wd/cutwords.json`
​
Every caption and graphic timing comes from cutwords.json. Do not remap the original
timings, the error compounds.
## 8. Captions
Word-level ASS. Groups of at most 3 tokens and 17 characters, split at sentence ends,
no orphan single words, each group held until the next begins so captions never blink
off. Poppins Bold around 108 px, white with a heavy outline, active word in the accent
colour, bottom-centre with a margin of about 300.
Convert spoken numbers to numerals. Fix transcription errors and read for sense, not
just spelling.
## 9. Graphics
Cards top-left at (44, 158). Gesture labels anchored to measured fingertip positions.
See [[Graphics and Branding]].
## 10. Render
Each card is a looped image input, windowed with `-t`, shifted with
`setpts=PTS+start/TB`, alpha-faded, composited with
`overlay=...:eof_action=pass:repeatlast=0`. Captions burn last.
Audio: `highpass=f=85`, `afftdn=nr=10:nf=-30`, `loudnorm=I=-14:TP=-1.5:LRA=11`, `alimiter=limit=0.95`.
Always pass -t DUR on the output. Looped image inputs otherwise run past the end of
the video, this once produced a 4-minute render from a 49-second cut.
## 11. Verify
`python scripts/verify.py OUT.mp4 wd 17`
`ffmpeg -i OUT.mp4 -af ebur128=framelog=quiet -f null -`
​
bounds.jpg shows the frame before and after every cut. Every one should show eyes on
the lens. Loudness should read about -14 LUFS.