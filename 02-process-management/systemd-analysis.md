# Lab 2: Process Management & Monitoring

## Scenario
A user reports that an EC2 instance is sluggish. I need to identify if a specific process is consuming too much CPU or Memory.

## Tasks Completed
1. **CPU Profiling**: Captured top processes using `top -b -n 1`.
2. **Memory Profiling**: Listed top 10 memory-consuming processes using `ps aux --sort=-%mem`.
3. **Log Investigation**: Practiced `journalctl -u <service>` (Conceptual) to check service health.

## Key Commands for AWS EC2:
- `top`: To see real-time resource usage.
- `ps aux`: To get a snapshot of all running processes.
- `systemctl status nginx`: To check if the web server service is active.
- `kill -9 <PID>`: To force-stop a runaway process.

## Interview Answer:
*"If an EC2 instance is slow, I first run `top` to check the Load Average and CPU usage. If I see a specific process hanging, I use `ps aux` to find its Process ID (PID) and investigate its logs using `journalctl`. If necessary, I can restart the service using `systemctl restart` or terminate a zombie process using `kill`."*
