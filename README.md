# YOLO sees every vehicle. Jev finds the one in the air.

One notebook, [`yolo_vs_jev.ipynb`](yolo_vs_jev.ipynb): YOLO26 and Jev 1.14 on the 34 frames of TypeLLM's cookbook
[Locate every vehicle in a video](https://typellm.ai/cookbook/locate-vehicles-in-a-video), where a car rises from a car
show, turns over and flies out of the picture. The question: is there a car in the air, and where?

| | car in the air found | false alarms | speed | cost |
|---|---|---|---|---|
| YOLO26n | 0 of 19 frames | 0 of 15 | about 30 fps on a laptop CPU | $0 |
| YOLO26s | 1 of 19 | 0 of 15 | about 16 fps | $0 |
| YOLO26m | 4 of 19 | 0 of 15 | about 8 fps | $0 |
| TypeLLM (its own published run) | 16 of 19 | 0 of 15 | not published | about $0.0001 a frame |
| Jev 1.14 | 17 of 19 | 0 of 15 | median 520 ms a frame | $0.000165 a frame |

The truth (`data/truth.json`) is a label by eye for each frame. YOLO counts as finding the car when it gives a box it calls
a vehicle that ends above the parked row. Jev is asked a Noul (is there a car in the air?) and a Box (where is it?).
Everything the test decides is fixed in [`config.json`](config.json), and every result carries its sha256. One run, one
clip: read the limits at the end of the notebook.

## Run it

```bash
uv sync
```

Open the notebook with the `.venv` kernel (VS Code or Jupyter). The YOLO part is free. The Jev part is paid (about $0.006
for the 34 frames) and reads `OPENROUTER_API_KEY` from the environment; its answers are saved in `results/jev.json`, so a
run without a key replays them instead of calling Jev.

## One trap

Through OpenRouter, images reach Jev only on the Decisions API (`/api/alpha/decisions`). Its System One API, the one the
TypeSafe SDK uses, refuses the SDK's multipart upload and drops base64 assets without an error: the answer comes back, but
Jev never saw the image (324 input tokens with it, 327 without).

## Credits

The frames are from TypeLLM's repository and are not included here: the notebook downloads them. YOLO26 is Ultralytics'
(AGPL-3.0). Jev is TypeSafe AI's decision model, called through OpenRouter.
