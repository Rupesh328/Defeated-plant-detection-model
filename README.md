# 🌿 Defected Plant Detection using OpenCV

This project detects **infected (defected)** plants in a farm image using **OpenCV and Python**.  
Each plant is segmented, labeled automatically, and classified as *healthy* or *infected* based on color analysis.

---

## 🧠 Features
- Automatic segmentation using **HSV color thresholds**
- Detection of **infected vs healthy** plants
- Dynamic **ID assignment (Top→Bottom, Left→Right)**
- Outputs:
  - 📄 Text file listing infected plant IDs
  - 🖼 Annotated image showing detections

---

## 🧰 Tech Stack
- Python 3.x  
- OpenCV  
- NumPy  

---

## 🚀 How to Run
1. Install dependencies:
   ```bash
   pip install opencv-python numpy
