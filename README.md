# 🚀 Multi-Process Task Scheduler with Advanced Scheduling Algorithms

> A comprehensive task scheduler demonstrating core Operating Systems concepts: process management, IPC, threading, synchronization, and **9 different CPU scheduling algorithms**.

## 📹 Demo Video

**Watch the full demonstration:**

[![Demo Video](UI_Images/MainUI.png)](Demo.mp4)

**[▶️ Click here to watch Demo.mp4](Demo.mp4)**

*Complete system walkthrough showing all features in action*

---

## 🎯 Quick Overview

This project implements a production-ready multi-process task scheduler with:
- **9 Scheduling Algorithms** (Priority, EDF, MLFQ, Gang, Round Robin, SJF, FIFO, Lottery, SRTF)
- **Real-time Web Dashboard** with live updates (200ms refresh rate)
- **Multi-process Architecture** with worker pools and CPU affinity
- **Thread-safe IPC** using shared memory with mutex/condition variables

![Main Dashboard](UI_Images/MainUI.png)
*Main Dashboard Interface - Real-time task monitoring with interactive controls*

---

## ✨ Key Features

### ⚙️ 9 Scheduling Algorithms

| Algorithm | Type | Best For |
|-----------|------|----------|
| **Priority-Based** | Non-preemptive | Explicit priority management |
| **EDF** (Earliest Deadline First) | Preemptive | Real-time deadline-critical tasks |
| **MLFQ** (Multi-Level Feedback Queue) | Preemptive | Interactive systems, adaptive priorities |
| **Gang Scheduling** | Non-preemptive | Coordinated parallel tasks |
| **Round Robin** | Preemptive | Fair time-sharing |
| **SJF** (Shortest Job First) | Non-preemptive | Minimizing waiting time |
| **FIFO/FCFS** | Non-preemptive | Simple first-come-first-served |
| **Lottery Scheduling** | Non-preemptive | Proportional-share resource allocation |
| **SRTF** (Shortest Remaining Time First) | Preemptive | Optimal waiting time |

### 🎨 Beautiful Web Dashboard

![Custom Task Addition](UI_Images/Custom_Task_Addition.png)
*Interactive task management with advanced options*

![Completed Tasks](UI_Images/Completed_Tasks.png)
*Task history and completion tracking*

![Dashboard Output](UI_Images/Output_Dashboard.png)
*Real-time statistics and visualization*

![CSV Export](UI_Images/CSV_output.png)
*Export functionality for data analysis*

### 🎯 Core Capabilities

- ✅ **Multi-process Architecture**: 3 worker processes (configurable) with CPU affinity
- ✅ **Real-time Progress Tracking**: Millisecond-precision progress bars
- ✅ **Thread-safe Operations**: Mutex locks and condition variables for synchronization
- ✅ **Live Monitoring**: 200ms auto-refresh dashboard (5 updates/second)
- ✅ **Task Management**: Add, cancel, and monitor tasks in real-time
- ✅ **Export Data**: CSV and JSON export for analysis
- ✅ **Simulation Scripts**: Automated workload scenarios
- ✅ **Graceful Shutdown**: Clean resource cleanup

---

## 🚀 Quick Start

### Prerequisites

- **Linux environment** (Ubuntu/Debian/WSL)
- **GCC compiler** with C11 support
- **POSIX-compliant system** (pthreads, System V IPC, CPU affinity)
- **Modern web browser** (Chrome, Firefox, Edge, Safari)

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd OS-Project

# Build the project
make

# Make scripts executable
chmod +x scripts/*.sh
```

### Running the System

```bash
# 1. Start the scheduler
./scripts/start_scheduler.sh

# 2. Start the web dashboard (in a new terminal)
./scripts/start_web_dashboard.sh

# 3. Open your browser
# Visit: http://localhost:8080

# 4. (Optional) Run automated simulation
./scripts/runSimulation.sh
```

### Adding Tasks

**Via Web Dashboard** (Recommended):
1. Open http://localhost:8080
2. Use the "Add Task" panel
3. Fill in task details (name, priority, duration, optional deadline/gang ID)

**Via Command Line**:
```bash
./scripts/add_task.sh "Data Processing" HIGH 5000
./scripts/add_task.sh "Backup Task" MEDIUM 10000
./scripts/add_task.sh "Low Priority Task" LOW 2000
```

---

## 📊 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Web Dashboard (Port 8080)                 │
│              Real-time UI with 200ms refresh                 │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                  Main Scheduler Process                      │
│         • Manages shared memory queue                        │
│         • Spawns & monitors worker processes                 │
│         • Handles graceful shutdown                          │
└───────────────────────┬─────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ Worker 0     │ │ Worker 1     │ │ Worker 2     │
│ (CPU Core 0) │ │ (CPU Core 1) │ │ (CPU Core 2) │
│              │ │              │ │              │
│ Thread Pool  │ │ Thread Pool  │ │ Thread Pool  │
└──────┬───────┘ └──────┬───────┘ └──────┬───────┘
       │                │                │
       └────────────────┼────────────────┘
                        │
                        ▼
        ┌───────────────────────────────┐
        │   Shared Memory Task Queue    │
        │   (Mutex + Condition Variable)│
        │                               │
        │   • Task array (100 capacity) │
        │   • Algorithm-aware ordering  │
        │   • Thread-safe operations    │
        └───────────────────────────────┘
```

---

## 📖 Scheduling Algorithms Explained

### Priority-Based (Default)
Tasks execute based on priority levels (HIGH → MEDIUM → LOW). Uses binary search insertion for O(log n) efficiency.

### EDF (Earliest Deadline First)
Real-time algorithm that schedules tasks with the earliest deadline first. Perfect for time-critical applications.

### MLFQ (Multi-Level Feedback Queue)
Dynamic priority adjustment - tasks consuming excessive CPU time are automatically demoted to lower priority levels.

### Gang Scheduling
Groups related tasks (same gang_id) to execute together, ensuring coordination for parallel applications.

### Round Robin
Time-sliced circular scheduling with configurable quantum (default: 2000ms). Ensures fair CPU distribution.

### SJF (Shortest Job First)
Selects tasks with shortest execution time first, minimizing average waiting time.

### FIFO/FCFS
Simple first-come-first-served based on task creation time.

### Lottery Scheduling
Weighted random selection based on tickets - higher ticket count = higher probability of selection.

### SRTF (Shortest Remaining Time First)
Preemptive version of SJF - always selects task with shortest remaining execution time.

---

## 🎮 Usage Examples

### Switch Scheduling Algorithm

Use the dashboard dropdown or API:
```bash
curl -X POST http://localhost:8080/api/set_algorithm \
  -H "Content-Type: application/json" \
  -d '{"algorithm": "MLFQ"}'
```

### Monitor System

**Web Dashboard**: Open http://localhost:8080

**Terminal Monitoring**:
```bash
./scripts/monitor.sh
```

### Run Simulation

```bash
./scripts/runSimulation.sh
```

This demonstrates:
- Priority-based scheduling behavior
- Concurrent execution across workers
- Queue management under load
- Mixed workload handling

### Export Data

```bash
# Generate CSV report
./scripts/report.sh my_report.csv

# Or export via dashboard
# Click "Export" → "CSV" or "JSON"
```

### Cleanup

```bash
# Stop scheduler and clean all resources
./scripts/cleanup.sh
```

---

## ⚙️ Configuration

Edit `config.h` to customize:

```c
#define MAX_TASKS 100              // Queue capacity
#define NUM_WORKERS 3              // Worker processes
#define MAX_THREADS_PER_WORKER 4   // Thread pool size
```

**Scheduling Parameters** (in `task_queue.c`):
- Round Robin quantum: 2000ms
- MLFQ time slice: 1000ms
- MLFQ max CPU time: 5000ms

After changes, rebuild:
```bash
make clean && make
```

---

## 🏗️ Project Structure

```
OS-Project/
├── src/                    # Source code
│   ├── scheduler.c        # Main scheduler process
│   ├── worker.c           # Worker process with CPU affinity
│   ├── task_queue.c       # Queue operations (all algorithms)
│   ├── web_server.c       # HTTP server for dashboard
│   └── ...
├── web/                    # Dashboard files
│   ├── index.html
│   ├── dashboard.js
│   └── dashboard.css
├── scripts/                # Management scripts
│   ├── start_scheduler.sh
│   ├── start_web_dashboard.sh
│   ├── runSimulation.sh
│   └── ...
├── UI_Images/             # Dashboard screenshots
├── Demo.mp4               # Demonstration video
└── README.md              # This file
```

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| **Scheduler won't start** | Run `./scripts/cleanup.sh` to clear shared memory |
| **Tasks not executing** | Check worker logs in `logs/` directory |
| **Dashboard not loading** | Verify scheduler is running, check port 8080 availability |
| **Permission errors** | Run `chmod +x scripts/*.sh` |

For detailed troubleshooting, see logs in `logs/` directory.

---

## 📈 Performance Optimizations

- **Binary search insertion** for priority queues (O(log n))
- **Condition variable waits** instead of busy polling
- **CPU affinity binding** for cache optimization
- **Millisecond-precision timing** using `clock_gettime()`
- **Automatic cleanup** of completed tasks

---

## 👥 Project Team

- **Raja Amar** (FA23-BCS-086)
- **Abdul Haseeb** (FA23-BCS-120)
- **Nouman Zahid** (FA23-BCS-085)

## 📚 Course Information

**Course:** CSC323 - Operating System  
**Instructor:** Ma'am Haseena Kainat  
**Institution:** COMSATS University Islamabad  
**Date:** November 13, 2025

---

## 📄 License

This project is developed as part of an academic course assignment.

---

## 🔗 References

1. Silberschatz, A., Galvin, P. B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley.
2. The Austin Group. (2018). *The Open Group Base Specifications Issue 7* (POSIX.1-2017).
3. Linux manual pages: shmget(2), shmat(2), pthreads(7), clock_gettime(2).

---

**⭐ Star this repo if you find it helpful!**

**💡 For detailed technical documentation, see the complete project report.**
