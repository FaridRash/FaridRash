<div align="center">

# Ali Rashidi (Farid)
### Computer Vision & Deep Learning Engineer · Thermal-IR Payload, IGNIS CubeSat

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?logo=vercel&logoColor=white)](https://faridrash.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/faridrash/)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:farid.rash@gmail.com)

</div>

---

## About

I build computer vision pipelines for **medical imaging**, **Earth Observation** and **astronomical data**, from the physics of the sensor to a containerized inference service.

- 🎓 M.Sc. Data Science, University of Naples Federico II (expected February 2027)
- 🛰️ Payload Supervisor on the IGNIS CubeSat mission
- 📍 Naples area, Italy
- 💼 Open to computer vision and deep learning roles

---

## Selected Projects

### 🛰️ IGNIS CubeSat: thermal-infrared payload
SNR and imaging performance modelling for an Earth Observation CubeSat, and the subject of my M.Sc. thesis. Python simulations of field of view, ground footprint and radiometric signal under orbital conditions. My analysis of mission timing led to a recommendation to postpone launch by about 5 months for better early-mission image quality.

### 🧠 Brain hemorrhage segmentation from head CT
Reproduced a published method, then built better models: a 2.5D U-Net and a fine-tuned 3D nnU-Net, combined so that a mark is kept only when both see a bleed.

- **73.3% pooled Dice** in five-fold testing on 75 patients, up from 57.1% for my reproduction of the paper
- **63.8% on 51 scans from another hospital** (76.4% without one scan whose expert marks look doubtful)
- Now testing false alarms on scans without bleeds

**[Explore the interactive 3D results](https://brain-bleed-3d.farid-rash.workers.dev/)**

Research prototype, not for clinical use.

### 🗺️ [SLAM + multi-object tracking](https://github.com/FaridRash/slam-track-fusion) (in progress)
Visual SLAM and YOLO + ByteTrack tracking on TUM RGB-D. SLAM tracked 571 of 573 frames; tracker tuning and track merging cut fragmented IDs from 104 to 34. Now working on placing tracked objects in the SLAM map's 3D frame.

### 📡 [Radio galaxy morphology classification](https://github.com/FaridRash/Morphological_Classification_of_Radio_Galaxies_H5)
CNN classifying FR0 / FRI / FRII sources from about 18,000 grayscale images, around 82% test accuracy. Deployed on Cloud Run with a [Streamlit demo](https://morphologicalclassificationofradiogalaxiesh5-7dpxrx9n4wkenetga.streamlit.app/).

### 🧬 [Brain tumor segmentation](https://github.com/FaridRash/Brain-tumor-multimodal-image-CT-MRI-)
YOLOv8-seg with transfer learning on multimodal CT and MRI data.

### 📈 [Forex RL agent](https://github.com/FaridRash/Forex-Trader) (experimental)
DQN agent in PyTorch for EUR/USD, with custom state design and stop-loss / target logic.

---

## Currently Learning

GPU programming with CUDA and C++ on a Quadro P2000, starting with a [CT preprocessing pipeline](https://github.com/FaridRash/cuda-ct-pipeline-): environment set up, kernels and profiling next.

---

## Tech Stack

**Languages**

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)
![Bash Script](https://img.shields.io/badge/bash_script-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)

**ML / DL**

![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=Keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![OpenCV](https://img.shields.io/badge/opencv-%23white.svg?style=for-the-badge&logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED.svg?style=for-the-badge&logo=onnx&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68.svg?style=for-the-badge&logo=ultralytics&logoColor=white)
![mlflow](https://img.shields.io/badge/mlflow-%23d9ead3.svg?style=for-the-badge&logo=numpy&logoColor=blue)

**GPU & HPC**

![nVIDIA CUDA](https://img.shields.io/badge/cuda-000000.svg?style=for-the-badge&logo=nVIDIA&logoColor=green)
![C++](https://img.shields.io/badge/CUDA%20C++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)

**Data & Compute**

![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Plotly](https://img.shields.io/badge/Plotly-%233F4F75.svg?style=for-the-badge&logo=plotly&logoColor=white)

**Infrastructure & Tools**

![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white)
![Anaconda](https://img.shields.io/badge/Anaconda-%2344A833.svg?style=for-the-badge&logo=anaconda&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-%23FE4B4B.svg?style=for-the-badge&logo=streamlit&logoColor=white)
![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)
