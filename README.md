# Face Recognition Attendance System

A real-time **Face Recognition Attendance System** built using Python, OpenCV, and the `face_recognition` library. The system detects faces through a webcam, recognizes registered students, displays their names, and automatically records their attendance with the current time in a CSV file.

## 🚀 Features

* Real-time face detection using a webcam
* Face recognition using facial encodings
* Automatic attendance marking
* Prevents duplicate attendance entries
* Records the exact attendance time
* Displays the recognized person's name on the webcam
* Simple CSV-based attendance storage

## 🛠️ Technologies Used

* **Python**
* **OpenCV**
* **NumPy**
* **face_recognition**
* **OS**
* **Datetime**

## 📁 Project Structure

```text
Face-Recognition-Attendance/
│
├── ImagesAttendance/
│   ├── Person1.jpg
│   ├── Person2.jpg
│   └── Person3.jpg
│
├── Attendance.csv
├── main.py
└── README.md
```

## ⚙️ How It Works

### 1. Store Images

Add images of the people whose attendance needs to be recorded inside the `ImagesAttendance` folder.

The filename is used as the person's name.

For example:

```text
ImagesAttendance/
├── Sarthak.jpg
├── Rahul.jpg
└── Aman.jpg
```

### 2. Generate Face Encodings

The program reads each image and converts the detected face into a numerical **face encoding**.

```python
encode = face_recognition.face_encodings(img)[0]
```

These encodings are later compared with faces detected from the webcam.

### 3. Capture Webcam Feed

OpenCV accesses the computer's webcam:

```python
cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)
```

The webcam continuously captures frames.

### 4. Detect and Recognize Faces

The captured frame is resized for faster processing and the faces are detected.

```python
facesCurFrame = face_recognition.face_locations(imgS)
encodesCurFrame = face_recognition.face_encodings(
    imgS,
    facesCurFrame
)
```

The detected face is compared with the stored face encodings.

### 5. Mark Attendance

If a match is found, the person's name is displayed and attendance is recorded.

```text
Sarthak,01:42:15
```

The program checks whether the person's name already exists in `Attendance.csv` to avoid marking attendance multiple times.

## 📦 Installation

Install the required Python libraries:

```bash
pip install opencv-python
pip install numpy
pip install face-recognition
```

> **Note:** The `face_recognition` package depends on `dlib`. On some systems, installing `dlib` may require additional build tools.

## ▶️ How to Run

Clone the repository:

```bash
git clone https://github.com/your-username/Face-Recognition-Attendance.git
```

Move into the project directory:

```bash
cd Face-Recognition-Attendance
```

Run the Python program:

```bash
python main.py
```

Make sure your webcam is connected and working.

## 📊 Attendance Output

Attendance is stored in:

```text
Attendance.csv
```

Example:

```csv
Name,Time
Sarthak,09:15:32
Rahul,09:17:04
Aman,09:20:18
```

## 🧠 Algorithm

The basic workflow is:

```text
Registered Images
       ↓
Face Detection
       ↓
Face Encoding
       ↓
Webcam Capture
       ↓
Detect Face
       ↓
Generate Face Encoding
       ↓
Compare With Stored Encodings
       ↓
Recognized?
    ↙       ↘
  Yes        No
   ↓          ↓
Mark       Ignore
Attendance
```

## 🔮 Future Improvements

* Add a graphical user interface
* Store attendance in a database
* Add student registration functionality
* Add login/authentication
* Generate attendance reports
* Add email notifications
* Improve recognition accuracy
* Add multiple-camera support
* Deploy the system as a web application

## 👨‍💻 Author

**Sarthak Sharma**

B.E. Computer Science & Engineering

## ⭐ Acknowledgements

This project uses:

* OpenCV for image processing and webcam access
* `face_recognition` for face detection and recognition
* NumPy for numerical operations

---

If you find this project useful, consider giving the repository a ⭐ on GitHub!
