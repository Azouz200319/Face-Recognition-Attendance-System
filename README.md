\# Face Recognition-Based Attendance System



\*\*Development Year:\*\* 2025



\## Overview



This project implements a face recognition-based attendance management system using Python and computer vision techniques. It uses a webcam to detect and recognize individuals in real time and records their attendance automatically.



The system combines face detection, facial image collection, and machine learning classification to identify registered individuals and record their attendance with timestamps.



\## Technologies Used



\- Python

\- OpenCV

\- NumPy

\- Scikit-learn

\- K-Nearest Neighbors (KNN)

\- Streamlit

\- Pandas



\## Main Features



\- Real-time face detection using Haar Cascade.

\- Facial image collection and preprocessing.

\- Face recognition using the K-Nearest Neighbors (KNN) algorithm.

\- Webcam-based identification.

\- Automated attendance recording with timestamps.

\- Attendance storage in CSV files.

\- Attendance data visualization using Streamlit.

\- Voice notification when attendance is recorded.



\## Project Structure



```text

Face-Recognition-Attendance-System/

│

├── add\_faces.py

├── test.py

├── app.py

├── background.png

│

├── data/

│   └── haarcascade\_frontalface\_default.xml

│

├── Attendance/

│

├── README.md

└── requirements.txt

```



\## How It Works



1\. \*\*Face Registration:\*\* The system captures facial images through a webcam and associates them with the individual's name.

2\. \*\*Data Preprocessing:\*\* Captured face images are resized to a fixed dimension and stored for training.

3\. \*\*Model Training:\*\* A K-Nearest Neighbors classifier is trained using the collected facial data.

4\. \*\*Face Recognition:\*\* The webcam detects faces and the trained classifier predicts their identities.

5\. \*\*Attendance Recording:\*\* Attendance is recorded in CSV files with the corresponding name and timestamp.

6\. \*\*Attendance Visualization:\*\* Streamlit is used to display attendance records.



\## Installation



Install the required dependencies:



```bash

pip install opencv-python numpy scikit-learn pandas streamlit streamlit-autorefresh pywin32

```



\## Usage



\*\*1. Register faces:\*\*



```bash

python add\_faces.py

```



\*\*2. Run face recognition and attendance recording:\*\*



```bash

python test.py

```



Press `O` to record attendance and `Q` to exit.



\*\*3. Launch the attendance dashboard:\*\*



```bash

streamlit run app.py

```



\## Development



Developed in 2025 as a practical project exploring computer vision, face recognition, and automated attendance management.

