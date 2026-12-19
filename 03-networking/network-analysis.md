# Lab 3: Linux Network Troubleshooting for Cloud Engineers

## Scenario
An application running on an EC2 instance is unreachable from the internet. I need to troubleshoot the network layer step-by-step.

## Tasks Completed
1. **Interface Check**: Used `ip addr` to verify the instance's private IP assignment.
2. **Port Audit**: Used `ss -tlnp` to verify if the application is actively listening on the target port (e.g., 80 or 443) and bound to `0.0.0.0` (all interfaces).
3. **DNS Audit**: Used `dig` to verify that DNS resolution is working properly.
4. **Outbound Test**: Used `curl -I` to verify outbound internet connectivity.

## Key Linux Commands for Network Debugging:
- `ip addr`: Shows assigned IP addresses and network interfaces.
- `ss -tlnp`: Lists all listening TCP/UDP ports and their associated PIDs.
- `dig <domain>`: Tests DNS query resolution.
- `curl -I <URL>`: Fetches HTTP response headers to test web connectivity.
- `traceroute <IP>`: Traces the hop-by-hop network path.

## Interview Answer:
*"If a web app on EC2 is unreachable, I troubleshoot from the inside out:
1. First, I run `ss -tlnp` to make sure the app process is actually listening on port 80/443 and bound to `0.0.0.0`.
2. Next, I run `curl -I http://localhost` to test local HTTP response.
3. If local tests pass, the issue is outside the OS—likely an AWS **Security Group** (firewall) blocking inbound traffic or a missing **Route Table** entry in the VPC."*
