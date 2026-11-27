# Smart-Attendance-Management-System-Using-Face-Recognition
An automated student attendance management system developed using Python and OpenCV. It uses Haar Cascade for face detection and LBPH for face recognition to identify registered students through a webcam and automatically record their attendance with date and time in CSV files.

# Smart Attendance Management System Using Face Recognition

## 1. Project Overview

The Smart Attendance Management System Using Face Recognition is an automated attendance management application developed using Python and Computer Vision.

The system uses a webcam to capture student facial images, detect faces, and recognize registered students using the Local Binary Patterns Histograms (LBPH) face recognition algorithm.

Once a registered student is identified, the system automatically records their attendance along with their roll number, name, date, and time. Attendance records are stored in CSV files, reducing the need for manual attendance-taking.

## 2. Project Objectives

- Automate the traditional manual attendance process.
- Implement face detection and recognition using Computer Vision.
- Identify registered students through webcam input.
- Maintain attendance records digitally.
- Reduce duplicate attendance entries.
- Improve the efficiency of student attendance management.

## 3. Key Features

### 3.1 Student Registration
- Accepts student roll number and name.
- Captures facial images using a webcam.
- Stores up to 60 facial images per student.
- Organizes captured images into individual student folders.

### 3.2 Face Detection
- Uses Haar Cascade Classifier for face detection.
- Processes webcam frames in real time.
- Converts captured frames into grayscale images.
- Resizes detected facial images for recognition.

### 3.3 Face Recognition
- Implements the LBPH (Local Binary Patterns Histograms) algorithm.
- Trains a recognition model using registered student images.
- Identifies students based on trained facial data.
- Displays the recognized student's name and roll number.
- Displays "Unknown" for unrecognized faces.

### 3.4 Automatic Attendance Recording
- Automatically marks attendance when a registered student is recognized.
- Records student roll number, name, and attendance time.
- Generates date-based CSV attendance files.
- Prevents duplicate attendance entries for the same student on the same day.

### 3.5 Model Training
- Trains the face recognition model using collected facial images.
- Saves the trained model for future recognition.
- Stores student label information using Pickle.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Computer Vision and image processing |
| Haar Cascade | Face detection |
| LBPH | Face recognition algorithm |
| NumPy | Numerical operations and image data handling |
| Pickle | Saving and loading student labels |
| CSV | Attendance record storage |

## 5. System Workflow

1. Student Registration: Student details are entered and facial images are captured using a webcam.
2. Dataset Creation: Captured facial images are stored in individual student folders.
3. Model Training: The LBPH face recognizer is trained using the collected images.
4. Face Detection: The webcam continuously captures frames and detects faces.
5. Face Recognition: The detected face is compared with the trained recognition model.
6. Attendance Marking: Recognized students are automatically marked present.
7. Record Storage: Attendance information is saved in a date-based CSV file.

## 6. Project Structure

```text
Smart-Face-Recognition-Attendance-System/
│
├── 1_register_student.py
├── 2_train_model.py
├── 3_take_attendance.py
├── config.py
├── requirements.txt
│
├── dataset/
│   └── Student face images
│
├── trained_model/
│   ├── trainer.yml
│   └── labels.pickle
│
├── attendance_records/
│   └── Daily attendance CSV files
│
├── test_config.py
└── test_register_student.py
```

## 7. Installation and Setup

### Prerequisites

- Python 3.x
- Webcam
- pip package manager

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 2: Navigate to the Project Directory

```bash
cd Smart-Face-Recognition-Attendance-System
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Register Students

```bash
python 1_register_student.py
```

Enter the student's roll number and name. The webcam will capture facial images.

### Step 5: Train the Recognition Model

```bash
python 2_train_model.py
```

This generates the trained recognition model and student label information.

### Step 6: Start Attendance

```bash
python 3_take_attendance.py
```

The webcam will detect and recognize registered students and automatically record their attendance.

Press Q to stop the webcam session.

## 8. Testing

The project includes test files for configuration paths and student registration input handling.

Run the tests using:

```bash
python -m unittest discover
```

## 9. Expected Output

- Successful student registration.
- Facial image capture through webcam.
- Trained face recognition model.
- Recognized student name and roll number displayed on screen.
- Unknown face identification.
- Automatic attendance records saved in CSV format.

## 10. Data Privacy and Security

Facial images are biometric information. Student images and attendance records should only be collected and used with appropriate permission.

Personal datasets, generated attendance records, and private student information should not be uploaded to public repositories.

## 11. Future Enhancements

- Graphical user interface for easier interaction.
- Attendance dashboard with student statistics.
- Attendance report generation in PDF and Excel formats.
- Database integration for centralized record management.
- Admin login and authentication.
- Improved face recognition under different lighting conditions.

## 12. Conclusion

The Smart Attendance Management System demonstrates the application of Computer Vision and Machine Learning in automating educational administration.

By integrating face detection, LBPH-based face recognition, and automated CSV record management, the system provides a practical approach to reducing manual attendance work and improving the efficiency of student attendance tracking.

## Project Information

- Project Name: Smart Attendance Management System Using Face Recognition
- Domain: Artificial Intelligence and Computer Vision
- Programming Language: Python
- Project Type: Software Application
- Purpose: Academic and Educational Project
