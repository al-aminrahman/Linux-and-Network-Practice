# Linux for Cloud Engineers – Practice Repository

## About
This repository documents my hands-on Linux practice for AWS Cloud Engineering.  
I am focusing on real-world server administration, troubleshooting, and security tasks that are required to manage EC2 instances, Lambda environments, and cloud-native infrastructure.
## Project Structure
'''.
├── 01-linux-basics
│   └── permissions-and-ssh.md
├── 02-process-management
│   ├── cpu-spike
│   │   ├── analysis.md
│   │   ├── busy.log
│   │   ├── df_h.txt
│   │   ├── free_h.txt
│   │   ├── top10mem.txt
│   │   └── top_output.txt
│   └── systemd-analysis.md
├── 03-networking
│   └── connectivity
│       ├── dns_test.txt
│       ├── ip_addr.txt
│       ├── listening_ports.txt
│       ├── localhost_test.txt
│       ├── network-analysis.md
│       ├── server.pid
│       └── tracepath.txt
├── 04-storage
│   ├── disk-management.md
│   └── disk-usage.txt
├── 05-cpu
│   ├── cpu-analysis.md
│   ├── cpu-load.txt
│   ├── cpu-specs.txt
│   └── cpu-usage.txt
├── 06-logs
│   ├── app.log
│   └── log-analysis.md
└── README.md
'''
## What I'm Learning
- File system navigation and permissions
- Process management (ps, top, kill)
- Network troubleshooting (curl, ping, ip, netstat)
- Disk and memory management (df, du)
- SSH key management and secure access
- Log analysis and disk cleanup scenarios

## Structure
| Folder | Topic |
|--------|-------|
| `01-linux-basics/` | Navigation, file creation, permissions |
| `02-process-management/` | Monitoring and killing processes |
| `03-networking/` | Connectivity and port checks |
| `04-scenarios/` | Interview-style problem solving |

## How I Practice
Every task follows this cycle:
1. **Scenario**: A real-world cloud problem (e.g., "Disk full on EC2")
2. **Commands**: The Linux commands used to diagnose and fix it
3. **Outcome**: What I learned and how it applies to AWS

## Goal
To be able to confidently answer: *"How comfortable are you with Linux?"* in a cloud engineering interview by demonstrating hands-on troubleshooting, not just memorized commands.

---
*Built with GitHub Codespaces + bash*
