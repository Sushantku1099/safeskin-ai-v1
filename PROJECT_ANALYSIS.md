# SafeSkin AI V1 — Binary Skin Lesion Classification

V1 is the binary dermoscopic classification project. The local snapshot includes a FastAPI backend, a browser frontend, two saved Keras models and a reporting workflow. Its main API entry point is `backend/main.py`.

## Verified implementation

- The bundled DenseNet201 and InceptionV3 checkpoints both accept 224 × 224 RGB images and end in one sigmoid output. The API resizes the input, scales pixels to 0–1, averages the two outputs and reports Benign or Malignant using a `> 0.173` rule. [Binary inference](backend/main.py#L270)
- The API combines Grad-CAM overlays from the two networks and supports report history, PDF generation and deletion. [Grad-CAM](backend/main.py#L198) · [Report generation](backend/main.py#L337)
- The public HAM10000 DenseNet201 training script is a related single-backbone experiment. It has an image-row-stratified validation split. The local application includes a second network, and the supplied files contain no training notebook or split manifest tying the released checkpoints to an evaluation. [Public training source](https://github.com/Sushantku1099/Skin-Cancer-Detection-HAM10000-Binary-CNN/blob/main/train_binary_dermnet.py)

## Local setup

From this project folder, start the API in one terminal using Python 3.12.

```sh
cd backend
python3.12 -m venv venv
./venv/bin/python -m pip install -r requirements.txt
./venv/bin/python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

From this project folder, start the frontend in a second terminal.

```sh
python3.12 -m http.server 3000 --bind 127.0.0.1 --directory frontend
```

Open [the V1 frontend](http://127.0.0.1:3000/). The default database is `backend/safeskin-v1.db`. To select a different database, set `DATABASE_URL` in the process environment or in `backend/.env.local`.

## Verification

A Python 3.12 smoke test loaded both supplied checkpoints and processed a synthetic image in a temporary backend copy. It verified a binary response, Grad-CAM output, PDF generation, history and deletion. The frontend served on port `3000` and its script targeted the V1 API on `8000`.

## Review findings

- The saved weights use Keras 3.10.0. The bundled TensorFlow 2.15 dependency targeted Keras 2, and `python-dotenv` was missing from the original requirements. The local setup now declares a Keras 3 runtime and the dotenv dependency. [Requirements](backend/requirements.txt)
- Binary threshold performance, lesion-level split integrity and external validation remain unverified. The API includes unauthenticated report routes and stores uploaded images in a directory it serves directly, so the local run instructions bind to loopback. [API configuration](backend/main.py#L55) · [Report routes](backend/main.py#L385)
