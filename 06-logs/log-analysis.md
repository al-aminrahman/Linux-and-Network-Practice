# Lab 6: Log Analysis & Debugging

## Why it matters for AWS:
In AWS, logs are stored in **CloudWatch Logs**. However, when you SSH into an EC2 instance to fix a broken website, you must be able to search the local Linux logs (like `/var/log/syslog` or `/var/log/nginx/error.log`).

## Key Commands:
- `grep "ERROR" file.log`: Finds all errors.
- `tail -f file.log`: Watches logs in real-time as users visit the site.
- `grep -i`: Case-insensitive search (finds 'error' and 'ERROR').

## Interview Answer:
*"If an application is throwing 500 errors, I SSH into the instance and use `tail -f` on the application log to see the errors as they happen. I then use `grep` to filter for specific keywords like 'Timeout' or 'Permission Denied' to find the root cause quickly."*
