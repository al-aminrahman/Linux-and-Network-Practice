# Lab 4: Disk & Storage Management

## Scenario
An application on an EC2 instance is crashing because it cannot write new log files. I need to find where the space is being used.

## Tasks Completed
1. **Partition Check**: Used `df -h` to see which disk partition is full.
2. **Directory Deep-Dive**: Used `du -sh` to calculate the size of specific folders.
3. **Storage Insight**: Understood how AWS EBS volumes appear as block devices in Linux.

## Key Commands for AWS EC2:
- `df -h`: Shows disk space across all mounted drives.
- `du -sh *`: Summarizes space usage in the current directory.
- `lsblk`: Lists all block devices (disks) attached to the instance.

## Interview Answer:
*"When a server has disk issues, I start with `df -h`. If the root partition is at 100%, I navigate to `/var/log` and use `du -sh *` to find the largest logs. I then clear space safely to restore service."*
