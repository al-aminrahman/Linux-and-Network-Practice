#Lab 1: SSH Permissions & Key Management

#Scenario ..
4. **verification**: verified using 'ls -l' that the permission string is '-rw------'.

Scenario ..
AWS EC2 instances are accessed via SSH. If a private key is "world-readable," anyone ont the local machine could steal it. SSH enforces a rule that private keys MUST not be accessible by others. Setting 'chmod 600' ensures only the owner can read/write the key.
## Interview Answer:
*"If an SSH connection to an EC2 instance fails with a 'permissions are too open' error, I know that the .pem file has insecure permissions. I fix this by running `chmod 600 <keyfile>`, which restricts access to only the file owner."*
