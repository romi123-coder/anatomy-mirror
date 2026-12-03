# Anatomy Mirror

A web page that shows a skull, brain, face muscles and hand bones over your live webcam image. Parts are named in English and Roman Urdu.

## Run it

You need Python 3 and a desktop browser (Chrome or Edge). The first load needs internet for three.js and MediaPipe.

```powershell
python -m http.server 8000
```

Run that inside this folder, open `http://localhost:8000`, press **Turn on camera** and allow it.
To look around without a camera, open `http://localhost:8000/?demo`.

## Features

- Skull, brain, muscles and eyes that follow the head
- Jaw that opens with your mouth
- Hand bones with finger and bone names
- X-ray and solid looks
- Reveal: whole head, left, right, top, lower face, or a lens that follows your fingertip
- Fit sliders and a save photo button

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `anatomy.bin`, `anatomy.json` | The prepared 3D models and label positions |
| `tools/build_anatomy.py` | Makes those two files from the BodyParts3D source models |

## Privacy

The video is processed in the browser and is not uploaded.

## Credits

- Anatomy models: BodyParts3D, © The Database Center for Life Science, licensed under CC Attribution-Share Alike 2.1 Japan. Models were simplified and re-aligned. `anatomy.bin` and `anatomy.json` are shared under the same licence.
- three.js (MIT) and MediaPipe Tasks Vision (Apache 2.0), loaded from a CDN.
- Idea inspired by the X-Ray Mirror demo: https://masterofvfx2070.github.io/xray-mirror/
- Built by Roman with Claude Code.

Educational only. Not a medical tool and not a scan of you.
