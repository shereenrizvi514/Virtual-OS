# 🖥️ Virtual OS Simulator

A modern web-based Operating System simulator built using **Python Flask**, **HTML**, **CSS**, and **JavaScript**.

This project simulates core Operating System functionalities such as:

- ⚙️ Process Management
- 🧠 CPU Scheduling
- 💾 Memory Management
- 📁 File System Simulation
- 📊 Real-time CPU Monitoring

> Designed for **educational purposes** to help students understand OS concepts visually and interactively.

---

## 🚀 Features

### ⚙️ Process Management
- Create processes
- Kill processes
- View running processes
- Process state handling

### 🧠 CPU Scheduling

Implemented scheduling algorithms:

| Algorithm | Description |
|-----------|-------------|
| **FCFS** | First Come First Serve |
| **SJF** | Shortest Job First |

Displays:
- Waiting Time
- Turnaround Time
- Execution Order

### 💾 Memory Management
- Allocate memory blocks
- Free memory blocks
- Display used / free memory

### 📁 File System Simulation
- Create files
- Delete files
- Read file content
- Folder hierarchy simulation

### 📊 CPU Dashboard
- Real-time CPU usage simulation
- Dynamic graphs using **Chart.js**
- Smooth UI updates

---

## 🛠️ Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Backend** | Python, Flask, REST APIs |
| **Frontend** | HTML5, CSS3, JavaScript, Chart.js |

---

## 🎨 UI Features

- 🌑 Dark Theme
- 🪟 Glassmorphism Design
- 📱 Responsive Layout
- ✨ Smooth Animations
- 🗂️ Sidebar Navigation
- 📊 Interactive Dashboard

---

## 📂 Project Structure

```bash
OS_lab_final_project/
│
├── backend/
│   ├── app.py
│   ├── models.py
│   ├── process_api.py
│   ├── fs_api.py
│   ├── memory_api.py
│   ├── scheduler.py
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── process.html
│   ├── filesystem.html
│   ├── memory.html
│   ├── cpu.html
│   └── static/
│       ├── css/
│       │   └── styles.css
│       ├── js/
│       │   ├── app.js
│       │   └── charts.js
│       └── assets/
│
├── README.md
└── .gitignore
```

---

## 🔌 API Endpoints

### Process APIs
```
POST   /process/create
GET    /process/list
DELETE /process/kill/<id>
```

### Scheduler APIs
```
GET    /process/schedule?algo=fcfs
GET    /process/schedule?algo=sjf
```

### File System APIs
```
POST   /fs/create
DELETE /fs/delete
GET    /fs/list
```

### Memory APIs
```
POST   /memory/allocate
POST   /memory/free
GET    /memory/status
```

---

## ▶️ Installation & Setup

### 1. Clone Repository
```bash
git clone <repository-url>
cd OS_lab_final_project
```

### 2. Install Dependencies
```bash
pip install -r backend/requirements.txt
```

### 3. Run Flask Backend
```bash
python backend/app.py
```

Backend will run on: **http://127.0.0.1:5000**

### 4. Open Frontend

Open `frontend/index.html` in your browser.

---

## 📸 Screenshots

> *(Add screenshots here)*

| Dashboard | Process Manager |
|-----------|----------------|
| ![Dashboard](screenshots/dashboard.png) | ![Process](screenshots/process.png) |

| Memory Manager | CPU Graphs |
|----------------|-----------|
| ![Memory](screenshots/memory.png) | ![CPU](screenshots/cpu.png) |

---

## 🎯 Project Objectives

The main objective of this project is to provide a **practical and visual understanding** of Operating System concepts through an interactive web application.

This simulator helps students learn:

- ✅ Process Scheduling
- ✅ Memory Allocation
- ✅ File Management
- ✅ CPU Monitoring
- ✅ Backend API Integration

---

## 🔮 Future Improvements

- [ ] Authentication System
- [ ] Database Integration
- [ ] Real Process Simulation
- [ ] Multi-user Support
- [ ] Advanced Scheduling Algorithms
- [ ] Docker Deployment

---

## 👨‍💻ن Author

> Developed as an **Operating System Lab Final Project**.

---

<div align="center">
  <sub>Built with ❤️ for OS Education</sub>
</div>
