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
<img width="511" height="767" alt="image" src="https://github.com/user-attachments/assets/5d9080c1-b163-4483-81a4-2865e2c15394" />
<img width="525" height="721" alt="image" src="https://github.com/user-attachments/assets/4d152499-bb73-4e94-8ec6-c631b39a80d2" />
<img width="341" height="798" alt="image" src="https://github.com/user-attachments/assets/62a99151-22ab-4fb0-afb1-2d8c64b74f7b" />
