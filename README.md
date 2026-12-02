# PixelPop — AI Image Enhancer

FastAPI + OpenCV image enhancer with a responsive single-page UI and local SQLite history.

## Run (Windows)
```
python -m venv venv
venv\Scripts\activate
pip install -r backend\requirements.txt
cd backend
uvicorn main:app --reload
```
Open http://127.0.0.1:8000 (API docs at /docs). On macOS/Linux activate with `source venv/bin/activate`.

## Enhancement options
Choose a Natural, Vivid, or Soft look, then set the strength and output size in the UI.
The built-in OpenCV pipeline works without model weights and applies denoising,
local contrast, and restrained sharpening. Optional 2× output uses Lanczos
resampling to increase pixel dimensions; interpolation cannot recover detail
that is missing from the source image.

## Models (backend/models/)
The model loads once at startup. The first match wins:
- `*.pt`: your TorchScript model (`pip install torch`). Assumes RGB, NCHW, values 0-1 in and out. Edit `TorchScriptEnhancer.enhance` in `enhancer.py` if your training differs.
- `*.pb`: an OpenCV super-resolution model such as `EDSR_x2.pb` (name format `<algo>_x<scale>.pb`).
- Nothing: the built-in OpenCV pipeline runs, no download needed. This is image processing, not a learned super-resolution model.

## Database
SQLite file at `backend/data/app.db`; images in `backend/data/images/`. Table `jobs` stores filename, model, sizes, selected look, strength, output scale, processing time, and date. Existing databases are migrated on startup.

## Endpoints
`POST /api/enhance` accepts multipart fields `file`, `style` (`natural`, `vivid`, or `soft`), `strength` (`0`-`1`), and `scale` (`1` or `2`). Also: `GET /api/images/{id}/{original|enhanced}`, `GET /api/history`, `DELETE /api/history/{id}`, `GET /api/health`.
