# YOLO sees every vehicle. Jev finds the one in the air.

One notebook, [`yolo_vs_jev.ipynb`](yolo_vs_jev.ipynb): YOLO26 and Jev 1.14 on the 34 frames of TypeLLM's cookbook
[Locate every vehicle in a video](https://typellm.ai/cookbook/locate-vehicles-in-a-video), where a car rises from a car
show, turns over and flies out of the picture. Two questions: is there a car in the air, and where? And what is each
vehicle YOLO finds?

| | car in the air found | false alarms | speed | cost |
|---|---|---|---|---|
| YOLO26n | 0 of 19 frames | 0 of 15 | about 30 fps on a laptop CPU | $0 |
| YOLO26s | 1 of 19 | 0 of 15 | about 16 fps | $0 |
| YOLO26m | 4 of 19 | 0 of 15 | about 8 fps | $0 |
| TypeLLM (its own published run) | 16 of 19 | 0 of 15 | not published | about $0.0001 a frame |
| Jev 1.14 | 17 of 19 | 0 of 15 | median 520 ms a frame | $0.000165 a frame |

| what YOLO26n boxes | YOLO26n calls it | Jev 1.14 calls it |
|---|---|---|
| the truck | bus in 31 frames and truck in 3, by its most confident box (in 11 it boxes it as both) | truck, in 34 of 34 |
| the Cybertruck, a pickup | car | car, in 34 of 34 (truck in 30 of 34 under a first rule that did not say where a pickup goes) |
| the other three cars | car | car, in 102 of 102 boxes |
| the car in the air | person once, bird once | car in 14 of 17 crops, truck in 2, not a vehicle in 1 |

The truth (`data/truth.json`) is a label by eye for each frame. YOLO counts as finding the car when it gives a box it calls
a vehicle that ends above the parked row. Jev is asked a Noul (is there a car in the air?) and a Box (where is it?); then
each box is cropped from the frame and Jev is asked a Choice, what is in it, all the boxes of a frame in one request
($0.000144 a frame). Everything the test decides is fixed in [`config.json`](config.json), and every result carries the
sha256 of the parts of it that it depends on. One run, one clip: read the limits at the end of the notebook.

## Run it

```bash
uv sync
```

The videos need [ffmpeg](https://ffmpeg.org) on the `PATH`. Open the notebook with the `.venv` kernel (VS Code or
Jupyter). The YOLO part is free. The Jev parts are paid (about $0.01 for the 34 frames) and read `OPENROUTER_API_KEY`
from the environment; their answers are saved in `results/jev.json` and `results/jev_names.json`, so a run without a key
replays them instead of calling Jev.

It ends by writing `output/yolo_vs_jev.mp4`: the YOLO clip, which pauses 2 s on its "person" and its "bird", then
the Jev clip, which pauses 2 s with the car in the air right over the truck, with a fade to black between them and at
the end, 23 s at 30 fps. The music is not in the
repo, as its license does not allow sharing it on its own: download the track named in `config.json` into
`data/music.mp3` and the video gets it; without it, the video has no sound.

## One trap

Through OpenRouter, images reach Jev only on the Decisions API (`/api/alpha/decisions`). Its System One API, the one the
TypeSafe SDK uses, refuses the SDK's multipart upload and drops base64 assets without an error: the answer comes back, but
Jev never saw the image (324 input tokens with it, 327 without).

## Credits and license

The frames are from TypeLLM's repository and are not included here: the notebook downloads them. YOLO26 is Ultralytics'
(AGPL-3.0). Jev is TypeSafe AI's decision model, called through OpenRouter.

The notebook's own code is under the MIT license ([`LICENSE`](LICENSE)); YOLO26 keeps its own AGPL-3.0 license.
