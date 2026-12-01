# NOP — National Olympiad Project

NOP is a Python and Flask-based face recognition attendance application. It uses a webcam to identify registered people, records detection events, and provides a browser interface for managing identities and viewing activity.

## Features

- Live webcam face detection and recognition
- Registration of known faces with names and contact details
- Review and registration of unknown faces
- SQLite-backed person records
- Detection timeline stored as JSON logs
- Live video stream in the web interface
- Start and stop controls for face recognition

## Technology

- **Backend:** Python, Flask, Flask-SocketIO
- **Database:** SQLite with Flask-SQLAlchemy
- **Face recognition:** OpenCV and `face_recognition` / `dlib`
- **Frontend:** HTML, CSS, and JavaScript
- **Additional storage:** TinyDB

## Requirements

- Python 3.7–3.10 (Python 3.10 is best suited to the bundled Windows wheels)
- A webcam
- A C++ build toolchain may be needed when installing `dlib` on unsupported systems
- Windows users can use a bundled wheel from [`Backupresources`](Backupresources) if `dlib` cannot be installed normally

## Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/thewhiteant/NOP.git
cd NOP
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If `dlib` fails to install on Windows, install the wheel matching your Python version from `Backupresources`, for example:

```bash
pip install Backupresources/dlib-19.22.99-cp310-cp310-win_amd64.whl
pip install -r requirements.txt
```

## Running the Application

```bash
python Main.py
```

The application starts on:

**http://localhost:5000**

When the process starts, it also starts the face-recognition thread. Use the web interface to stop or restart recognition.

## Usage

- **Home:** View registered people and manage their records
- **Add Face:** Register a new person and upload a profile image
- **Unknown Faces:** Review faces detected for the first time
- **Timeline:** Inspect recognition events and logs
- **Live:** View the webcam stream
- **Start / Stop:** Control face recognition

Registered images are stored in `UI/static/DB/Saved_imgs`, while newly detected unknown faces are stored in `UI/static/DB/imgs`. Recognition events are written under `UI/static/DB/Logs`.

## Project Structure

```text
NOP/
├── Main.py                 # Application entry point
├── Dsystem/
│   └── Vision.py           # Webcam and face recognition logic
├── UI/
│   ├── app.py              # Flask routes and Socket.IO server
│   ├── templates/          # Web pages
│   └── static/             # Images, database files, CSS, and JavaScript
├── helpers/                # Database and utility helpers
├── Backupresources/        # Prebuilt dlib wheels
├── Achivements_of_This_Project/
└── requirements.txt
```

## Notes

- Run the app from the repository root so relative paths resolve correctly.
- Camera access and face-recognition accuracy depend on the operating system, camera quality, and lighting.
- This project uses a development server and is not configured for production deployment.
- Face data and activity logs may be sensitive; do not expose the server publicly without appropriate authentication and privacy controls.

## Project Website

[National STEM Olympiad](https://www.nationalsteamolympiad.com/)

## Contributors

- [@sowme62](https://github.com/sowme62)
- [@thisisoppi](https://github.com/thisisoppi)
