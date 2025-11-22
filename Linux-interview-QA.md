# 🐧 Linux Interview Questions & Answers for AWS DevOps Engineer

This document contains real-time Linux scenario-based interview questions tailored for AWS DevOps roles managing EC2, automation, CI/CD pipelines, networking, and security.

---

## ❓ 1. How do you find which process is using high CPU or memory?

### ✅ Answer:

Use the `top`, `htop`, or `ps` commands.

top
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head

## ❓ 2. How do you check open ports on a server?

### ✅ Answer:
ss -tulnp
or:
netstat -tulnp

## ❓ 3. How do you check disk usage?

### ✅ Answer:
Check overall disk usage:
df -h
Find which directory consumes the most storage:
du -sh /* | sort -h

## ❓ 4. How do you restart or manage services?

###✅ Answer:

systemctl status nginx
systemctl restart nginx
systemctl enable nginx

## ❓ 5. How do you search for a string inside logs?

### ✅ Answer:

grep "ERROR" /var/log/messages
Recursive search:

grep -R "timeout" /var/log/

## ❓ 6. How do you change file permissions and ownership?

### ✅ Answer:

chmod 755 deploy.sh
chown ec2-user:ec2-user deploy.sh

## ❓ 7. How do you run a process in the background and check it?

### ✅ Answer:

Run command in background:


command &
View background jobs:

jobs
Bring job to foreground:


fg %1

## ❓ 8. How do you find the server's IP address?

### ✅ Answer:

hostname -I
ip addr show

## ❓ 9. How do you kill a hung or stuck process?

### ✅ Answer:
Find process ID:

ps aux | grep java
Kill the process:

kill -9 <PID>
## ❓ 10. How do you schedule a recurring task in Linux?
### ✅ Answer:
Edit cron:

crontab -e

Example: Run script every 5 minutes:

*/5 * * * * /opt/scripts/backup.sh
## ❓ 11. How do you extract and compress tar archive files?

### ✅ Answer:

Create archive:

tar -czvf backup.tar.gz /data
Extract archive:

tar -xzvf backup.tar.gz
## ❓ 12. How do you check system performance?

### ✅ Answer:

top
free -h
vmstat 1 5
iostat
## ❓ 13. How do you add a new user and give sudo access?

### ✅ Answer:
Create user:

adduser devops
passwd devops
Grant sudo:

usermod -aG sudo devops     # Ubuntu
usermod -aG wheel devops    # Amazon Linux / RHEL

## ❓ 14. How do you find recently modified files?

### ✅ Answer:
bash
Copy code
find / -type f -mtime -1

## ❓ 15. How do you view system and kernel logs?

### ✅ Answer:

journalctl -xe
dmesg | less

## ❓ 16. How do you check environment variables?

### ✅ Answer:

printenv
echo $PATH

## ❓ 17. How do you list all running services?

### ✅ Answer:

systemctl list-units --type=service

## ❓ 18. How do you mount additional storage in an EC2 Linux instance?

### ✅ Answer:

lsblk
sudo mkfs -t xfs /dev/xvdf
sudo mkdir /data
sudo mount /dev/xvdf /data
Make mount persistent:
sudo nano /etc/fstab

## ❓ 19. How do you test network connectivity?

### ✅ Answer:

ping google.com
curl -I https://amazon.com
telnet hostname port

## ❓ 20. How do you update packages?

### ✅ Answer:
For Ubuntu:
sudo apt update && sudo apt upgrade -y

For Amazon Linux / RHEL:
sudo yum update -y