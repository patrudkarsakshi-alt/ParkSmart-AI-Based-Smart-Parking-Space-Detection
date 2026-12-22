# 🚘 ParkSmart: AI-Based Smart Parking Space Detection

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Project-Deep%20Learning-blueviolet?style=for-the-badge](https://img.shields.io/badge/Project-Deep%20Learning-blueviolet?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Domain-AI%20%26%20Computer%20Vision-blue?style=for-the-badge](https://img.shields.io/badge/Domain-AI%20%26%20Computer%20Vision-blue?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Language-Python-yellow?style=for-the-badge](https://img.shields.io/badge/Language-Python-yellow?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Framework-TensorFlow-orange?style=for-the-badge](https://img.shields.io/badge/Framework-TensorFlow-orange?style=for-the-badge)" />
\</p>

\<p align="center">
&#x20; \<b>An Intelligent Parking Space Detection System Powered by Deep Learning and Computer Vision.\</b>
\</p>

---

## 📌 1. Project Overview

**ParkSmart** is an AI-powered smart parking detection system developed using Deep Learning and Computer Vision.

The system uses a Convolutional Neural Network (CNN) to analyze parking-space images and identify whether individual parking spaces are **FREE (Available)** or **BUSY (Occupied)**.

It visually displays parking-space status using colored bounding boxes, helping users understand parking availability more efficiently.

The main goal is to reduce the time spent searching for available parking spaces through intelligent image-based detection.

## 🎯 2. Problem Statement

Finding an available parking space in crowded parking areas can be difficult and time-consuming.

Traditional parking systems often require manual monitoring, which can lead to inefficient parking management and unnecessary traffic congestion.

**ParkSmart aims to address this problem by using Artificial Intelligence to identify available and occupied parking spaces from images.**

## 💡 3. Project Objectives

- Develop an intelligent parking detection system using Deep Learning.
- Classify parking spaces as FREE or BUSY.
- Implement CNN-based image classification.
- Process parking images using OpenCV.
- Visually display parking-space availability.
- Calculate the number of available and occupied spaces.
- Explore AI-based solutions for smarter parking management.

## ✨ 4. Key Features

| Feature                | Description                                                         |
| ---------------------- | ------------------------------------------------------------------- |
| Image Classification   | Classifies parking spaces as FREE or BUSY.                          |
| CNN Model              | Uses a Convolutional Neural Network for image recognition.          |
| Image Processing       | Processes images using OpenCV.                                      |
| Parking Visualization  | Displays parking-space status using colored rectangles.             |
| Availability Counting  | Calculates available and occupied spaces.                           |
| Performance Evaluation | Evaluates the model using accuracy, precision, recall and F1-score. |
| Confusion Matrix       | Visualizes classification performance.                              |

## 🛠️ 5. Technologies Used

| Technology       | Purpose                                |
| ---------------- | -------------------------------------- |
| Python           | Primary programming language           |
| TensorFlow       | Deep Learning framework                |
| Keras            | CNN model development                  |
| CNN              | Parking-space image classification     |
| OpenCV           | Image processing                       |
| NumPy            | Numerical operations                   |
| Pandas           | Data organization                      |
| Matplotlib       | Data visualization                     |
| Scikit-learn     | Dataset splitting and model evaluation |
| Jupyter Notebook | Development environment                |

## 📂 6. Dataset Information

**Dataset:** CNRPark+EXT

The CNRPark+EXT dataset contains parking-space images captured under different environmental and lighting conditions.

It is used to train and evaluate the CNN model.

**Classification Categories:**

- 🟢 FREE: Available parking space.
- 🔴 BUSY: Occupied parking space.

Dataset reference:

[https://cnrpark.it/](https://cnrpark.it/)

## 🧠 7. Deep Learning Model Architecture

ParkSmart uses a Convolutional Neural Network (CNN) for parking-space classification.

**CNN Architecture:**

1. Input Layer: 128 × 128 × 3
2. Rescaling Layer: Pixel normalization
3. Convolution Layer: 32 filters
4. Max Pooling Layer
5. Convolution Layer: 64 filters
6. Max Pooling Layer
7. Convolution Layer: 128 filters
8. Max Pooling Layer
9. Flatten Layer
10. Dense Layer: 128 neurons
11. Dropout Layer: 40%
12. Output Layer: 2 classes using Softmax activation

**Optimizer:** Adam

**Loss Function:** Sparse Categorical Crossentropy

**Evaluation Metric:** Accuracy

## ⚙️ 8. Project Workflow

```text
          PARKSMART AI
                |
                ▼
       Dataset Collection
                |
                ▼
       Image Preprocessing
                |
                ▼
       Dataset Splitting
                |
                ▼
       CNN Model Building
                |
                ▼
        Model Training
                |
                ▼
       Model Evaluation
                |
                ▼
      Parking Image Input
                |
                ▼
       CNN Classification
                |
                ▼
       Parking Detection
                |
                ▼
      FREE / BUSY Results
                |
                ▼
       Availability Display
```

## 📁 9. Project Folder Structure

```text
ParkSmart/
│
├── dataset/
│   ├── CNRPark-Patches-150x150/
│   └── dataset_processed/
│
├── models/
│   ├── ParkSmart_CNN.keras
│   └── best_parksmart.keras
│
├── test_images/
│   ├── parking1.jpg
│   └── parking_lot.jpg
│
├── results/
│
├── ParkSmart.ipynb
│
└── README.md
```

## 🚀 10. Installation and Execution

### Step 1: Clone the repository

```bash
git clone https://github.com/patrudkarsakshi-alt/ParkSmart-AI-Based-Smart-Parking-Space-Detection.git
```

### Step 2: Open the project folder

```bash
cd ParkSmart-AI-Based-Smart-Parking-Space-Detection
```

### Step 3: Install the required libraries

```bash
pip install tensorflow opencv-python numpy pandas matplotlib scikit-learn pillow
```

### Step 4: Prepare the dataset

Download and extract the CNRPark+EXT dataset and configure the dataset paths according to the notebook.

### Step 5: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 6: Run the notebook

Open `ParkSmart.ipynb` and execute the notebook cells in sequential order.

## 📊 11. Expected Output

The system classifies parking-space images into two categories:

| Parking Status | Visualization      |
| -------------- | ------------------ |
| 🟢 FREE        | Green bounding box |
| 🔴 BUSY        | Red bounding box   |

The final parking detection output displays:

- Total parking spaces.
- Number of available spaces.
- Number of occupied spaces.
- Parking availability percentage.

*Actual output and model performance will depend on the trained model and test images.*

## 🔮 12. Future Enhancements

The following features can be added in future versions:

- Real-time parking detection using CCTV cameras.
- Automatic parking-space localization.
- Live parking availability dashboard.
- Web-based smart parking interface.
- Database integration for parking history.
- Parking notifications for users.
- Integration with IoT-based parking systems.

## 🌍 13. Real-World Applications

- Shopping malls
- Hospitals
- Airports
- Colleges and universities
- Office buildings
- Public parking areas
- Smart city infrastructure

## 🎓 14. Academic Information

| Detail                  | Information                                       |
| ----------------------- | ------------------------------------------------- |
| Project Title           | ParkSmart: AI-Based Smart Parking Space Detection |
| Project Domain          | Artificial Intelligence and Computer Vision       |
| Project Type            | Deep Learning                                     |
| Programming Language    | Python                                            |
| Development Environment | Jupyter Notebook                                  |
| Model                   | Convolutional Neural Network (CNN)                |
| Dataset                 | CNRPark+EXT                                       |
| Framework               | TensorFlow and Keras                              |

## 👩‍💻 15. Developer

**Developed as a Final-Year BCA Deep Learning Project.**

Project Name: ParkSmart

**Objective:** Applying Artificial Intelligence and Deep Learning to solve real-world parking management challenges.

## 📜 16. License

This project is developed for academic and educational purposes.

Dataset usage and redistribution are subject to the original dataset's terms and conditions.

---

\<p align="center">   \<h2 align="center">🚘 PARKSMART AI\</h2>   \<h3 align="center">SMART PARKING • SMARTER FUTURE\</h3>   \<p align="center">     Thank you for visiting our project! ❤️   \</p> \</p>

\<p align="center">   ⭐ If you find this project interesting, consider giving it a star! \</p>
