# ANPR - Car Plate Recognition

This project implements a full Automatic Number Plate Recognition (ANPR) pipeline in Python using OpenCV and Tesseract OCR.

Pipeline flow:

```
Camera -> Detection -> Alignment -> OCR -> Regex Validation -> Temporal Confirmation -> CSV Log
```

## Stages

| Stage | File | Description |
| --- | --- | --- |
| 0 | `src/camera.py` | Webcam check |
| 1 | `src/detect.py` | Detects plate-like contours |
| 2 | `src/align.py` | Perspective warps plate region to 450x140 |
| 3 | `src/ocr.py` | Reads characters with Tesseract |
| 4 | `src/validate.py` | Validates OCR output with regex |
| 5 | `src/main.py` | Full live pipeline with voting and CSV logging |

## Project Structure

```
car-plate-recognition/
|-- README.md
|-- requirements.txt
|-- src/
|   |-- camera.py
|   |-- detect.py
|   |-- align.py
|   |-- ocr.py
|   |-- validate.py
|   `-- main.py
|-- data/
|   `-- plates.csv
`-- screenshots/
```

## Requirements

- Python 3.10+
- Tesseract OCR installed on your machine

Python dependencies are listed in `requirements.txt`:

- `opencv-python>=4.8.0`
- `numpy>=1.24.0`
- `pytesseract>=0.3.10`

## Setup

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Install Tesseract separately:

- Windows: install from [UB Mannheim](https://github.com/UB-Mannheim/tesseract/wiki) and add it to PATH
- macOS: `brew install tesseract`
- Ubuntu/Debian: `sudo apt update && sudo apt install tesseract-ocr`

Verify:

```bash
tesseract --version
```

## Usage

Run each stage independently:

```bash
python src/camera.py
python src/detect.py
python src/align.py
python src/ocr.py
python src/validate.py
```

Run the full pipeline:

```bash
python src/main.py
```

Press `q` to quit any OpenCV window.

## Validation Rule

The project validates detected text using the Rwandan plate pattern:

```text
[A-Z]{3}[0-9]{3}[A-Z]
```

Examples:

- `RAA123A`
- `RAB456C`
- `RCA789Z`

## Output

Confirmed plates are saved to `data/plates.csv` with timestamps.

Example:

```csv
Plate Number,Timestamp
RAA123B,2026-03-13 10:05:32
RCA456A,2026-03-13 10:07:18
```