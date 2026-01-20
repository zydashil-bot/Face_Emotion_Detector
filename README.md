🧩 Step 1: Install Python Extension in VS Code

Open VS Code

Go to Extensions (Ctrl + Shift + X)

Search for Python

Install Python (by Microsoft)

📂 Step 2: Open Project Folder

Open VS Code

Click File → Open Folder

Select:

Face_Emotion_Detector

🐍 Step 3: Select Correct Python Interpreter (IMPORTANT)

Press Ctrl + Shift + P

Type:

Python: Select Interpreter


Choose:

Python 3.9.x ('venv')


Example:

.\venv\Scripts\python.exe


✅ This step fixes TensorFlow errors in VS Code.

🧪 Step 4: Verify Python Version

Open VS Code Terminal (Ctrl + ):

python --version


Expected output:

Python 3.9.13

📦 Step 5: Install Required Libraries (If Not Installed)
pip install tensorflow==2.10.0 keras==2.10.0 numpy==1.23.5 opencv-python

▶️ Step 6: Run the Program
Option 1: Run via Terminal
python main.py

Option 2: Run via VS Code

Open main.py

Click ▶ Run Python File

🎥 Camera Access Fix (If Webcam Doesn’t Open)

Close Zoom, Teams, Browser camera tabs

Try changing:

cv2.VideoCapture(0)


to:

cv2.VideoCapture(1)

🧠 Common VS Code Issues & Fixes
❌ TensorFlow Import Error

✔ Make sure interpreter is Python 3.9 (venv)

❌ Wrong Python Version in Terminal

Run:

where python


Ensure venv path appears first.

✅ Recommended VS Code Settings

Open settings.json:

{
  "python.defaultInterpreterPath": "venv\\Scripts\\python.exe",
  "python.terminal.activateEnvironment": true
}
