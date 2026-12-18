# Automatic Number Plate Recognition (ANPR)

An Automatic Number Plate Recognition system using Computer Vision and Deep Learning to detect vehicle license plates and extract the plate text from images or camera feeds.

## Overview

Automatic Number Plate Recognition (ANPR) is a computer vision application that identifies vehicle registration plates from visual input.

The project describes a detection and recognition pipeline using YOLO for license plate detection and EasyOCR/Tesseract for text extraction.

## System Architecture

1. **Input:** Vehicle image or camera feed.
2. **Object Detection:** YOLO identifies the license plate region.
3. **Text Recognition:** EasyOCR/Tesseract extracts the characters.
4. **Output:** Recognized license plate text.

## Technologies

- Python (verify the implementation)
- Computer Vision
- YOLO
- Darknet
- EasyOCR / Tesseract OCR
- OpenCV (if used in the implementation)

## Project Structure

```text
Automatic-ANPR/
│
├── Self_Code/
│   └── Project implementation
│
├── darknet/
│   └── YOLO / Darknet files
│
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/ManviChauhan01/Automatic-ANPR.git
cd Automatic-ANPR
```

### 2. Install dependencies

Check the project files for `requirements.txt` or other dependency instructions before installing the required libraries.

### 3. Configure the detection model

Check the model configuration, weights, and paths required by the implementation.

### 4. Run the application

Follow the execution instructions for the relevant script inside `Self_Code/`.

The exact entry-point script and execution command should be confirmed from the source code.

## Screenshots

Screenshots of the actual application, license plate detection, and recognized text will be added here.

## Applications

- Smart parking systems
- Automated vehicle identification
- Traffic monitoring
- Vehicle access control
- Security and surveillance systems

## Acknowledgements

This repository is based on the original project by [SaurabhKrGupta7788](https://github.com/SaurabhKrGupta7788/Automatic-ANPR).

Original repository: https://github.com/SaurabhKrGupta7788/Automatic-ANPR

Refer to the original repository's license and preserve applicable attribution.

## Author

Manvi Chauhan

GitHub: https://github.com/ManviChauhan01
