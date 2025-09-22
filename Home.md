# File Integrity Monitoring System (FIM)

Welcome to the Wiki for the **File Integrity Monitoring System**, a Python-based security solution designed to protect data integrity by detecting unauthorized changes to files.  

This project was developed as part of the **Information Assurance Lab Project** at HITEC University, Taxila.

---

## 🔹 Introduction
In today's digital era, protecting files from unauthorized access or modification is crucial.  
The File Integrity Monitoring System (FIM) continuously monitors files and directories, ensuring that any tampering, deletion, or modification is detected in real time.  

It provides:
- Real-time alerts
- Automatic backup of changed files
- Detailed reporting
- A secure, user-friendly GUI

---

## 🎯 Objectives
- Detect and alert on unauthorized file modifications.  
- Provide real-time monitoring and reporting.  
- Automate backup of modified files.  
- Generate and compare hash values for integrity verification.  
- Offer a secure, modern GUI for ease of use.  

---

## 🚀 Features
- **Initial Full Scan** – Computes and stores SHA-256 hashes of all files.  
- **Re-scan & Comparison** – Detects tampering or modifications.  
- **Real-Time Monitoring** – Uses `watchdog` to detect changes live.  
- **Email Alerts** – Sends Gmail notifications on file changes.  
- **Automatic Backup** – Creates timestamped backups of modified files.  
- **Export to Excel** – Generates detailed scan reports.  
- **Password-Protected GUI** – Secure interface with login credentials.  
- **Dark Mode UI** – Modern interface for better user experience.  
- **Exclude Paths** – Skip selected files/folders from scanning.  

---

## 🏗 System Architecture
- **Components**: Hash generator, file watcher, backup handler, email notifier, reporting module, GUI.  
- **Workflow**:
  1. User selects folder to monitor.  
  2. System performs initial scan and stores hashes.  
  3. Watchdog monitors changes in real time.  
  4. If change detected → backup + log + email alert.  
  5. User can export reports anytime.  

---

## 📊 Use Cases
1. **Start Initial Scan** – Generate baseline hashes.  
2. **Perform Re-scan** – Verify files against baseline.  
3. **Monitor Real-Time Changes** – Watchdog auto-detects.  
4. **Receive Alerts** – Email notifications sent instantly.  
5. **Backup Files** – Changed files auto-saved with timestamp.  
6. **Export Report** – Excel output for auditing.  
7. **Access GUI** – Secure login & configuration.  

---

## 📈 Results
- Successfully detects all file changes.  
- Email alerts tested with Gmail SMTP.  
- Backup system verified with multiple directories.  
- Excel reports generated accurately.  
- GUI tested with password protection.  

---

## ⚡ Challenges
- Handling file lock errors during backup.  
- Gmail SMTP configuration with App Passwords.  
- Performance with very large folders.  
- Ensuring GUI responsiveness.  

---

## 🔮 Future Enhancements
- Support for Linux/Mac.  
- Upload reports to cloud storage.  
- Integration with SIEM tools.  
- Role-based access in GUI.  

---

## 👨‍💻 Author
- **Khurram Shahzad**  
- Registration ID: 23-CYS-011  
- Department of Cyber Security  
- HITEC University, Taxila  
- 📧 Contact: **khurram132khan@gmail.com**

