# Face Recognition Based Attendance Monitoring System

A Python-based desktop application that uses facial recognition technology to automatically mark attendance. The system captures student faces, trains a recognition model, and marks attendance when recognized faces are detected.

## Features

- **Face Registration**: Capture multiple face images of students for training
- **Profile Training**: Train the system using collected face images
- **Attendance Tracking**: Real-time face recognition and automatic attendance marking
- **Student Database**: Manage student details (ID and Name)
- **Attendance Reports**: Generate daily attendance records in CSV format
- **Password Protection**: Secure access to training features
- **GUI Interface**: User-friendly Tkinter-based graphical interface

## Project Structure

```
Fip_final_project/
├── main.py                                      # Main application file
├── requirements.txt                             # Python dependencies
├── haarcascade_frontalface_default.xml         # Face detection cascade file
├── venv/                                        # Virtual environment (created during setup)
├── StudentDetails/                              # Folder for storing student information
│   └── StudentDetails.csv                      # Student registration data
├── TrainingImage/                              # Folder for storing training images
│   └── student_face_images.jpg                # Individual face samples
├── TrainingImageLabel/                         # Folder for trained models
│   ├── Trainner.yml                           # Trained face recognition model
│   └── psd.txt                                # Password file (auto-generated)
└── Attendance/                                  # Folder for attendance records
    └── Attendance_DD-MM-YYYY.csv              # Daily attendance reports
```

## Requirements

- **Python**: 3.11.9 or higher
- **Operating System**: Windows, macOS, or Linux
- **Webcam**: Required for capturing face images and attendance
- **RAM**: Minimum 4GB recommended

## Installation

### 1. Create Virtual Environment

```powershell
cd path/to/Fip_final_project
python -m venv venv
```

### 2. Activate Virtual Environment

**On Windows (PowerShell):**
```powershell
.\venv\Scripts\Activate.ps1
```

**On Windows (Command Prompt):**
```cmd
venv\Scripts\activate
```

**On macOS/Linux:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```powershell
pip install -r requirements.txt
```

Or install packages individually:
```powershell
pip install opencv-python numpy Pillow pandas
```

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| opencv-python | 4.12.0+ | Face detection and video capture |
| numpy | 2.2.6+ | Numerical computations |
| Pillow | 10.0.0+ | Image processing |
| pandas | 2.3.3+ | Data handling for attendance records |

## How to Run the Project

### 1. Activate the Virtual Environment

**Windows (PowerShell):**
```powershell
.\venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```cmd
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 2. Run the Application

```powershell
python main.py
```

The GUI window will open with three main sections.

## Usage Guide

### Section 1: For New Registrations (Right Panel)

1. **Enter Student ID**: Input the student's unique ID number
2. **Enter Student Name**: Type the student's full name (alphabetic characters only)
3. **Click "Take Images"**: 
   - A webcam window will open
   - The system will capture 100+ face images automatically
   - Press 'Q' to stop image capture early if needed
   - Ensure good lighting and face visibility
4. **Click "Save Profile"**:
   - Enter the password (set on first run)
   - The system trains the model with captured images
   - Confirmation message will appear

### Section 2: For Attendance (Left Panel)

1. **Click "Take Attendance"**:
   - Webcam opens for real-time face recognition
   - Detected faces are automatically marked in attendance
   - Attendance data includes ID, Name, Date, and Time
   - Press 'Q' to stop attendance marking
2. **View Records**: Attendance entries appear in the table above
3. **Quit**: Click to close the application

### Menu Options (Help Menu)

- **Change Password**: Modify the system password for training access
- **Contact Us**: View contact information
- **Exit**: Close the application

## First Time Setup

1. When you run the application for the first time, you'll be prompted to create a password
2. This password protects the "Save Profile" training function
3. Keep this password safe - you'll need it to train new profiles
4. You can change it anytime via Help → Change Password

## Important Notes

- **Image Quality**: Ensure good lighting conditions for better face recognition
- **Multiple Angles**: Capture faces from different angles for better accuracy
- **Face Visibility**: Keep the face clearly visible in the webcam frame
- **CSV Format**: Attendance records are saved as CSV files dated by day
- **Model File**: The trained model (Trainner.yml) is essential - don't delete it
- **Password File**: If lost, delete `TrainingImageLabel/psd.txt` to reset the password

## Output Files

After running the application:

- **StudentDetails/StudentDetails.csv**: Contains registered student information
  - Columns: SERIAL NO., ID, NAME

- **Attendance/Attendance_DD-MM-YYYY.csv**: Daily attendance records
  - Columns: ID, NAME, DATE, TIME

- **TrainingImageLabel/Trainner.yml**: Trained face recognition model

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Some file missing" error | Ensure `haarcascade_frontalface_default.xml` is in the project folder |
| Webcam not working | Check system webcam permissions and ensure no other app is using it |
| Low recognition accuracy | Capture more face images from different angles and lighting conditions |
| Module not found error | Activate venv and run `pip install -r requirements.txt` |
| Password forgotten | Delete `TrainingImageLabel/psd.txt` and restart the application |
| "No Registrations" error | Register at least one student before training |

## System Requirements Met

✅ Python 3.11.9 compatible
✅ Windows/macOS/Linux support
✅ Real-time face detection using Haar Cascades
✅ LBPH (Local Binary Patterns Histograms) face recognition
✅ Automated attendance logging
✅ GUI-based user interface

## License

This project is developed for educational purposes.

## Contact

For support or questions, contact: shubhamkumar8180323@gmail.com

---

**Last Updated**: December 2025
**Version**: 1.0
