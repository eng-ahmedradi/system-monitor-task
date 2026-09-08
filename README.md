# System Monitor Script

A Bash shell script for Linux system monitoring and resource reporting.

## Overview

This project provides a comprehensive system monitoring utility that tracks CPU usage, memory consumption, disk utilization, and running processes. It's designed to help system administrators and DevOps engineers quickly assess system health.

## Features

- **Disk Usage Monitoring** — Reports filesystem utilization and available space
- **CPU Usage Reporting** — Displays overall system CPU consumption
- **Memory Usage Reporting** — Shows RAM usage and available memory
- **Top Memory-Consuming Processes** — Identifies processes using the most memory
- **Threshold Alerts** — Warns when resource usage exceeds defined limits

## Technologies

- **Bash** — Shell scripting language
- **Linux utilities** — `df`, `top`, `free`, system commands

## Project Structure

```
system-monitor-task/
├── system_monitor.sh
├── README.md
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone https://github.com/eng-ahmedradi/system-monitor-task.git
cd system-monitor-task
```

Make the script executable:

```bash
chmod +x system_monitor.sh
```

## Usage

Run the monitoring script:

```bash
./system_monitor.sh
```

The script will display:
- Disk usage report
- CPU usage report
- Memory usage report
- Top memory-consuming processes
- Any threshold alerts

## Example Output

```
=== DISK USAGE ===
Filesystem     1K-blocks    Used Available Use%
/dev/sda1      103079892 45678234 57401658  45%

=== CPU USAGE ===
CPU Load: 1.23 (threshold: 2.00)

=== MEMORY USAGE ===
Total: 8192 MB | Used: 4096 MB | Available: 4096 MB

=== TOP MEMORY PROCESSES ===
(Top 5 processes by memory consumption)
```

## Skills Demonstrated

- Bash scripting
- Linux system administration
- System monitoring and diagnostics
- Shell command chaining and pipelines
- Text processing and parsing

## Author

Ahmed Radi El-Refaei

GitHub: [@eng-ahmedradi](https://github.com/eng-ahmedradi)

## Future Improvements

- Log monitoring data to file for historical tracking
- Email alerts for critical threshold exceedances
- Configurable threshold settings
- Performance graphing integration
- systemd timer for automated scheduled runs
