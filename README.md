# 🚗 PlateVision AI

## Automatic Number Plate Recognition System

---

## 📌 Overview

PlateVision AI is a computer vision-based Automatic Number Plate Recognition (ANPR) system developed using Python, OpenCV, and EasyOCR.

The project detects vehicle number plates from images, extracts the license plate region, and recognizes the vehicle registration number using Optical Character Recognition (OCR).

---

## 🚀 Features

* Vehicle number plate detection
* OCR-based text extraction
* Detection accuracy estimation
* OCR confidence calculation
* Image annotation with detected text
* Multiple image processing support
* CSV report generation

---

## 🛠️ Technologies Used

* Python
* OpenCV
* EasyOCR
* NumPy
* Pandas
* Matplotlib
* Imutils

---

## 📂 Project Structure

```bash
PlateVision-AI/
│
├── images/
├── outputs/
├── main.py
├── license_plate_results.csv
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/PlateVision-AI.git
```

### Move to Project Directory

```bash
cd PlateVision-AI
```

### Install Required Libraries

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

```bash
python main.py
```

---

## 🧠 Working Process

1. Read input vehicle image
2. Convert image to grayscale
3. Apply filtering and edge detection
4. Detect contours for number plate localization
5. Crop detected plate region
6. Extract text using EasyOCR
7. Display final annotated output
8. Store results in CSV format

---

## 📊 Output Generated

* Detected Number Plate
* OCR Confidence Score
* Detection Accuracy
* Annotated Output Image
* CSV Result File

---

## 📸 Example Output

```text
Detected Plate: KA01AB1234
OCR Confidence: 96.5%
Detection Accuracy: 92%

```
<img width="464" height="350" alt="download" src="https://github.com/user-attachments/assets/2c04212a-d5ca-40a5-a8db-1dde1a0ee5bf" />
<img width="464" height="350" alt="download" src="https://github.com/user-attachments/assets/1e88f040-1786-4d4a-be9e-df75a242333a" />
<img width="330" height="117" alt="download" src="https://github.com/user-attachments/assets/a163f3f1-01b9-44f2-96a3-25ea79100ac4" />
<img width="944" height="682" alt="download" src="https://github.com/user-attachments/assets/15167ff3-5bc8-4bf0-8e0d-4445812837d3" />







---

## 🔮 Future Enhancements

* Real-time webcam support
* Video stream detection
* Database integration
* Vehicle tracking system
* Deep learning-based detection



---

## 📜 License

This project is created for educational and learning purposes.
