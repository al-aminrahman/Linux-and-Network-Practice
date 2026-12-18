# Network Connectivity Investigation

## Scenario
An application deployed on port 8080 is unreachable from the client. Below is my troubleshooting approach.

## Step 1: Verify the app is actually listening
Command: `ss -tlnp | grep 8080`
Reason: If nothing is listening on port 8080, no amount of Security Group configuration will fix it. The app process must bind to `0.0.0.0:8080` to accept external traffic.

## Step 2: Check network interfaces and IP assignment
Command: `ip addr show`
Reason: Confirm the instance has a valid private IP. In AWS, if the ENI doesn’t have an IP, traffic can’t reach the instance.

## Step 3: Test local loopback
Command: `curl http://127.0.0.1:8080`
Reason: If localhost works but external access doesn’t, the issue is likely network/firewall (Security Group or NACL), not the application itself.

## Step 4: Validate DNS resolution
Command: `dig google.com +short`
Reason: AWS instances use VPC DNS (AmazonProvidedDNS). DNS failures prevent the instance from calling external APIs or being reached by public DNS names.

## Step 5: Trace the network path
Command: `tracepath <destination>`
Reason: Identifies where packets are dropped—useful for diagnosing routing table issues or blocked intermediate hops.

## AWS Mapping
- `ss -tlnp` → Check if application is bound to correct port on EC2.
- `ip addr` → Verify private IP assignment on the ENI.
- `curl 127.0.0.1:8080` → Isolate app issue vs. Security Group issue.
- `dig` → VPC DNS / Route 53 resolution.
- `tracepath` → Routing and NACL path analysis.

## Next Steps if Local Works but Remote Fails
1. Check Security Group inbound rules (port 8080 open to 0.0.0.0/0 or specific IP).
2. Check Network ACL (stateless, check both inbound/outbound).
3. Confirm instance has a Public IP or is behind a NAT Gateway / Load Balancer.
