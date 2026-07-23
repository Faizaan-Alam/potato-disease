# Potato Disease Detection — Swin-YOLO Hybrid

College demo project:
- **Swin-YOLO Hybrid** classifier (Swin Transformer backbone + YOLO-style FPN/PAN neck)
- Disease class + confidence + OpenCV severity %
- One-page Flask website

## Architecture

```
Image 224×224
    → Swin-T backbone (multi-scale features)
    → YOLO FPN (top-down) + PAN (bottom-up) neck
    → Classification head → Early Blight / Late Blight / Healthy
Severity → OpenCV HSV color mask (separate from the network)
```

## Setup

```bash
cd Potato_Disease_Segmentation
source .venv/bin/activate   # or: python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

## Run

```bash
python train.py          # train Swin-YOLO Hybrid → checkpoints/best.pt
python evaluate.py       # test accuracy
python predict.py dataset/potato_split/test/Potato___Late_blight/
python app.py            # website → http://127.0.0.1:5000
```

See `learn.txt` for viva notes and architecture details.
# potato-disease
