# Using it inside Claude
Upload ugc-video-edit.skill and click Save skill. That's the whole install. Next
time you send a raw talking-head video and ask for it to be cut down, the skill loads
automatically.
You don't need this repository to use the skill. The repo is for keeping, versioning
and sharing it.
## Running the scripts directly
### Dependencies
ffmpeg built with libass, delogo, loudnorm — check with ffmpeg -filters
Python 3.10+ with opencv-python, numpy, Pillow, sherpa-onnx
Poppins font, or edit the font path in the caption and card builders
`pip install --break-system-packages -q sherpa-onnx opencv-python numpy Pillow`
​
### The speech model
Word-level timestamps come from a Parakeet CTC model running under sherpa-onnx. About
100 MB, downloaded once:
`mkdir -p models && cd models`
`curl -sL -o m.tar.bz2 "<https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-nemo-parakeet_tdt_ctc_110m-en-36000-int8.tar.bz2>"`
`tar xf m.tar.bz2 && rm m.tar.bz2`
`​`
Everything after this point runs offline.
### First run
`mkdir wd`
`ffmpeg -y -i SRC.mp4 -vn -ac 1 -ar 16000 wd/audio.wav`
`python scripts/asr.py  wd/audio.wav wd/words.json`
`python scripts/cuts.py wd/audio.wav wd/words.json wd/segs.json`
​
Read the transcript it prints. Then continue with [[Pipeline]].
## Expected input
* vertical 1080x1920, 30fps or 60fps
* one person, static camera, talking to the lens
* English speech
Other aspect ratios work but the framing constants in `render_cut.py` assume 1080x1920.