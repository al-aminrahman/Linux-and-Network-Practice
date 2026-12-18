# Lab 5: CPU Profiling & Load Monitoring

## Scenario
The application is responding slowly. After verifying the disk is not full, I need to check if the CPU is being overwhelmed by a specific process or if the "Load Average" is higher than the number of available CPU cores.

## Tasks Completed
1. **Load Audit**: Used `uptime` to check the 1, 5, and 15-minute load averages.
2. **Process Audit**: Used `top` to identify processes using high `%CPU`.
3. **Spec Audit**: Used `lscpu` to verify the number of CPU cores (CPUs) available.

## Why this matters for AWS:
AWS EC2 instances come in different sizes (e.g., t3.micro vs c5.large). 
- **T-series instances** use "CPU Credits." If you run out of credits, AWS throttles your CPU performance to very low levels.
- **Load Average**: If my `lscpu` shows 2 cores, but my `uptime` load average is 5.0, the server is over-tasked and requests are queuing up.

## Interview Answer:
*"To diagnose high CPU, I use `top` and look at the `%us` (user) and `%sy` (system) metrics. If `%wa` is high, the CPU is actually waiting on the disk. On AWS, if I see high CPU on a burstable instance (like a t3.micro), I check the CloudWatch 'CPU Credit Balance' to see if the instance is being throttled."*
