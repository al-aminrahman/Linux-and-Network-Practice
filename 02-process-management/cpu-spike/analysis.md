If I were an interviewer and asked how you find the cause of high CPU usage, here is what I would do:

1. Check overall system health – run `df -h` to verify that the disk is not full.
2. Identify the CPU‑hungry process – run `top -b -n 1`.
3. Find the top memory consumers – run `ps aux --sort=-%mem | head -10`.
4. Check memory pressure – run `free -h`.
5. Check disk usage – run `df -h`.

By combining these checks I can quickly isolate the resource‑intensive process.
