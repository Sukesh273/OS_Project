# Smart CPU Process Manager

A local web-based CPU process management and monitoring system built with **Python, Flask, and psutil**. It provides live system and process information, process-priority controls, and interactive simulations of common CPU scheduling algorithms.

## Features

### Live system monitoring
- CPU usage, including per-core utilization
- Memory usage and total memory
- Process count, system uptime, platform, and load averages (where supported)
- Live process list with PID, name, user, status, CPU, memory, thread count, and priority

### Process management
- Search and inspect running processes
- Change a process priority
- Suspend and resume processes
- Send a terminate signal
- View a recent action log

Some actions require elevated permissions. Only manage processes when you understand the consequences.

### CPU scheduling simulations
The scheduling pages use a shared workload saved in the browser.

- First Come First Served (FCFS)
- Shortest Job First (SJF, non-preemptive)
- Shortest Remaining Time First (SRTF, preemptive)
- Priority scheduling (preemptive and non-preemptive)
- Round Robin (adjustable time quantum)
- Multilevel Feedback Queue (three queues with adjustable quanta)
- Algorithm comparison
- Rule-based scheduling recommender

The simulation pages can also be opened directly as HTML files; they do not require the Flask backend.

## Requirements

- Python 3.9 or newer recommended
- Flask 3.0 or newer
- psutil 5.9 or newer
- A modern web browser

## Installation

1. Extract the project ZIP file.
2. Open a terminal in the `smart-cpu-manager_2` directory (the directory containing `app.py`).
3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Run the application

Start the server:

```bash
python app.py
```

The application attempts to open your browser at:

```text
http://127.0.0.1:5000
```

If the browser does not open automatically, visit that address manually. Keep the terminal open while using the application. Press `Ctrl+C` in the terminal to stop the server.

### Permission note

Changing priority to a higher level, or managing processes owned by other users, may require administrator/root privileges.

- **Linux/macOS:** `sudo python app.py`
- **Windows:** Open a terminal as Administrator, then run `python app.py`

Run with elevated privileges only when necessary. The application can change, suspend, resume, and terminate processes.

## Pages

| Page | Description | Flask backend |
|---|---|---:|
| Dashboard (`index.html`) | Live CPU, memory, per-core load, and busiest processes | Yes |
| Process Monitor (`monitor.html`) | Searchable and sortable process list | Yes |
| Priority Control (`priority-control.html`) | Change priority, suspend, resume, terminate, and view the action log | Yes |
| FCFS (`fcfs.html`) | First Come First Served simulation and metrics | No |
| SJF (`sjf.html`) | Non-preemptive Shortest Job First simulation | No |
| SRTF (`srtf.html`) | Preemptive Shortest Remaining Time First simulation | No |
| Priority Scheduling (`priority-scheduling.html`) | Preemptive and non-preemptive priority scheduling | No |
| Round Robin (`round-robin.html`) | Round Robin simulation with adjustable time quantum | No |
| Multilevel Feedback Queue (`multilevel.html`) | Three-queue scheduling simulation | No |
| Compare Algorithms (`compare.html`) | Compare all six scheduling algorithms on one workload | No |
| Scheduling Recommender (`recommender.html`) | Rule-based recommendation evaluated using simulation | No |

## Project structure

```text
smart-cpu-manager_2/
├── app.py
├── requirements.txt
├── README.md
└── static/
    ├── index.html
    ├── monitor.html
    ├── priority-control.html
    ├── fcfs.html
    ├── sjf.html
    ├── srtf.html
    ├── priority-scheduling.html
    ├── round-robin.html
    ├── multilevel.html
    ├── compare.html
    ├── recommender.html
    ├── scheduler.js
    ├── common.js
    ├── pages.js
    ├── live.js
    └── style.css
```

## Backend API

The Flask application exposes these local JSON endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/system` | Returns system-level CPU, memory, uptime, and platform information |
| GET | `/api/processes` | Returns the latest sampled process list |
| GET | `/api/log` | Returns the recent process-action log |
| POST | `/api/action` | Changes priority or suspends, resumes, or terminates a process |

For `POST /api/action`, send JSON containing a numeric `pid` and an `action`. The supported actions are `priority`, `suspend`, `resume`, and `terminate`. The priority action also requires a `level` (`low`, `below`, `normal`, `above`, or `high`).

## Implementation notes

- A background sampler refreshes process and system information approximately every 1.5 seconds.
- The API serves the most recently sampled data to keep page requests responsive.
- The server binds to `127.0.0.1` rather than all network interfaces because it exposes process-control actions.
- Windows PID 0 (System Idle Process) is excluded from the displayed process list.
- Priority levels are mapped to Windows priority classes or Unix-like `nice` values, depending on the operating system.
- The scheduling pages share a workload stored in the browser.

## Troubleshooting

**The page does not open:** Make sure the terminal is still running `app.py`, then open `http://127.0.0.1:5000` manually.

**Port 5000 is already in use:** Stop the other application using that port, or close another running copy of this project.

**A process action is denied:** The current account may not have permission to manage that process. Restart the application with the required administrator/root privileges if appropriate.

**System information is not available immediately:** Wait a few seconds for the background sampler to collect its first snapshot, then refresh the page.

## Disclaimer

This project is intended for local educational and system-monitoring use. Process-control operations can disrupt applications or the operating system. Review the selected PID and action carefully before applying changes.
