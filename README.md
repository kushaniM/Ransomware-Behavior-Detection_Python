.

🛑 Ransomware Detection
🔧 Basic Requirements

Python 3.x installed

Operating System: Windows / Linux (tested on both)

Optional: psutil and os Python libraries (pip install psutil)

📌 Project Overview

Ransomware detection is one of the critical tasks in cybersecurity, as ransomware can encrypt or delete important files, causing severe data loss. This project demonstrates a basic approach to detecting potential ransomware activity on a system using Python.

The detection mechanism is based on two key behavioral patterns:

Process Monitoring: Observes all running processes and the files they have open.

File Modification Tracking: Checks if files have been modified unusually fast or in bulk, especially those with extensions often targeted by ransomware (e.g., .docx, .xls, .pdf).

If both suspicious activity patterns are observed simultaneously, the script raises an alert:

“Potential ransomware activity detected”

If no suspicious activity is detected:

“All is well”

This project provides a simple yet practical demonstration of behavioral-based ransomware detection.

🧠 How It Works

The script retrieves all active processes on the system using Python libraries such as psutil.

For each process, it identifies the files currently being accessed.

It checks if any file has a high-risk extension commonly targeted by ransomware.

It tracks modification times of these files and compares them with previous timestamps to detect unusual changes.

Alerts are triggered if a process is accessing and modifying files in a suspicious manner.

This approach mimics the behavior of real ransomware detection engines, though at a simplified level suitable for learning and experimentation.

🛠️ Features

Real-time monitoring of system processes

Detection of high-risk file modifications

Warning alerts for suspicious activity

Supports customizable file extensions

Lightweight Python implementation for educational purposes

📊 Technologies & Libraries

Python 3.x – Main programming language

psutil – For process and system monitoring

os & time – For file access and timestamp tracking

Optional: logging library for better alert reporting

▶️ Installation & Usage

Clone the repository:

git clone https://github.com/your-username/ransomware-detection.git
cd ransomware-detection


Install required libraries:

pip install psutil


Run the script:

python ransomware_detection.py


Monitor the console for alerts.
Modify the suspicious_extensions list to add or remove file types you want to monitor.

⚠️ Limitations

This is a basic detection system and cannot prevent real ransomware attacks.

Only monitors a subset of file types.

Does not include advanced machine learning or heuristic detection.

Should not be used as a replacement for professional antivirus or endpoint protection.

💡 Future Improvements

Integrate real-time logging to a file or dashboard

Implement machine learning models for anomaly detection

Expand detection to network and registry changes

Add cross-platform compatibility with macOS

Create email or SMS alerts when suspicious activity is detected

🎯 Purpose of the Project

Learn behavioral-based ransomware detection

Understand how malware affects system files in real-time

Build a portfolio-ready cybersecurity project for GitHub and interviews

👤 Author

Kushani kariyapperuma – Cybersecurity Enthusiast | Python Developer