<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,11,18,24&height=220&section=header&text=💻%20C%2B%2B%20Console%20Mastery&fontSize=55&fontAlignY=38&desc=Advanced%20Terminal-Based%20Applications%20%7C%20Algorithms%20%26%20Data%20Structures&descSize=18&descAlignY=58&fontColor=ffffff&animation=fadeIn" width="100%" />

<br/>

<img src="https://img.shields.io/badge/Language-C++11%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" />
<img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20Mac-4D4D4D?style=for-the-badge" />
<img src="https://img.shields.io/badge/Algorithms-DFS%20%7C%20BFS-FF6B6B?style=for-the-badge" />

<br/><br/>

*A collection of advanced, highly-interactive terminal-based applications built purely in C++. Showcasing data structures, pathfinding algorithms, file I/O, and ANSI-colored visual interfaces.*

</div>

---

## 📂 Projects Included

This repository contains two major C++ console applications:

### 1. 🤖 The Maze Runner: Autonomous Robot Simulation
A real-time terminal simulation that generates random mazes and visualizes classic pathfinding algorithms exploring them step-by-step.

### 2. 🎓 Edu Vault: Intelligent Student Management System
A secure, persistent database management system that uses raw data to analyze performance, assign badges, and predict AI career paths.

---

<div align="center">
  <h2>🤖 Project 1: The Maze Runner</h2>
</div>

A terminal-based C++ simulation that generates random mazes and visualizes two classic pathfinding algorithms: **Depth First Search (DFS)** and **Breadth First Search (BFS)**.

### 🚀 Features
- **Random Maze Generation:** Uses Recursive Backtracking to create unique `21x21` mazes dynamically.
- **Real-time Visualization:** Watch the robot explore the maze step-by-step using ANSI colors and console animations.
- **Performance Metrics:** Compares the efficiency (steps taken) of DFS vs. BFS in real-time.

### 🧠 Algorithms Implemented

| Algorithm | Approach | Pros | Cons |
|---|---|---|---|
| **Depth First Search (DFS)** | *Brave but Blind:* Rushes deep into a path until it hits a wall, then backtracks. | Memory efficient | Doesn't guarantee shortest path |
| **Breadth First Search (BFS)** | *Flood Fill:* Explores the maze layer-by-layer, expanding equally. | **Guarantees shortest path** | High memory usage |

### 💻 How to Run (Maze Runner)
```bash
# Compile
g++ -o maze maze_runner.cpp

# Execute (Windows)
maze.exe

# Execute (Linux/Mac)
./maze
```

---

<div align="center">
  <h2>🎓 Project 2: Edu Vault</h2>
</div>

Edu Vault goes beyond simple data storage by automatically analyzing student performance to assign badges and predict suitable AI career paths, backed by persistent file storage.

### 🚀 Key Features

| Feature | Description |
|---|---|
| 🔐 **Secure Access** | Admin authentication layer (`Password: admin123`). |
| 📊 **Automated Analytics** | Assigns Smart Badges (🌟 Elite Scholar, ⭐ Rising Star, ⚠️ Risk Alert). |
| 🤖 **AI Career Prediction** | Predicts career paths (e.g., Robotics Eng., Web Dev) based on CGPA & Branch logic. |
| 💾 **Persistent Storage** | Uses File Handling (`fstream`) to save data permanently in `nexus_db.dat`. |
| 🎨 **Visual Interface** | ANSI color-coded outputs and custom loading transitions. |

### 💻 How to Run (Edu Vault)
```bash
# Compile
g++ -o eduvault student_managment.cpp

# Execute (Windows)
eduvault.exe

# Execute (Linux/Mac)
./eduvault
```

---

## 🧰 Tech Stack

<div align="center">

<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" />
<img src="https://img.shields.io/badge/Data_Structures-FFB020?style=for-the-badge" />
<img src="https://img.shields.io/badge/File_I%2FO-4CAF50?style=for-the-badge" />
<img src="https://img.shields.io/badge/ANSI_Colors-9C27B0?style=for-the-badge" />

</div>

---

## 👥 Author

<a href="https://github.com/Aditya-Kumar24">
  <img src="https://img.shields.io/badge/Aditya_Kumar-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,11,18,24&height=100&section=footer" width="100%" />

</div>
