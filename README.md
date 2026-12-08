# Linux DevOps Lab Guide: Essential Commands in DevOps

## 1. Project Overview

This project provides practical experience with essential Linux administration and DevOps engineering skills.

It introduces Linux command-line operations, Bash scripting, system configuration, monitoring, logging, version control, containerisation, and deployment automation.

The aim is to build practical skills for managing and automating Linux-based infrastructure in a DevOps environment.

### Project Objectives

- Understand Linux fundamentals and command-line operations.
- Compare Linux and Windows for DevOps automation.
- Automate system administration tasks using Bash.
- Manage software packages and firewall configuration.
- Monitor system performance and maintain logs.
- Use Git for version control.
- Deploy applications using Docker.
- Manage background services using systemd.
- Build basic deployment automation scripts.

## 2. Prerequisites

The following tools and resources are required:

| Requirement | Description |
|---|---|
| Operating system | Ubuntu Linux |
| Virtual environment | Ubuntu VM or Linux server |
| Terminal | Ubuntu Terminal |
| Permissions | User with sudo privileges |
| Version control | Git |
| Scripting | Bash |
| Containerisation | Docker |
| Editor | Nano or Vim |

### Check the Linux Environment

```bash
uname -a
lsb_release -a
whoami
hostname
df -h
free -h
```

These commands display operating system information, Linux version, current user, hostname, disk space, and memory usage.

## 3. Project Directory Structure

The project is organised into separate directories for scripts, logs, configuration files, and practical exercises.

```text
linux-devops-lab/
│
├── README.md
│
├── scripts/
│   ├── hello.sh
│   ├── system-info.sh
│   ├── variables.sh
│   ├── file-check.sh
│   ├── setup.sh
│   ├── update-system.sh
│   ├── monitor.sh
│   └── deploy.sh
│
├── logs/
│   ├── setup.log
│   ├── update.log
│   └── system_metrics.log
│
├── config/
│
├── devops-project/
│   ├── linux.txt
│   ├── linux_backup.txt
│   ├── bash_script.txt
│   └── docker.txt
│
└── practice/
```

# 4. Task 1: Choosing an Operating System for DevOps Automation

## Objective

Compare Linux and Windows to determine which operating system is better suited to DevOps automation.

### 4.1 Linux vs Windows

| Feature | Linux | Windows |
|---|---|---|
| Scripting | Bash, Python, Shell | PowerShell, Python |
| Package management | APT, DNF, YUM | WinGet, Chocolatey |
| Containers | Native Linux container support | Docker Desktop, WSL2 |
| Automation | Cron, systemd, Ansible | Task Scheduler, PowerShell |
| CI/CD | Strong platform support | Strong platform support |
| Server deployment | Widely used | Common in Microsoft environments |
| Administration | Command-line focused | GUI and command-line tools |

### 4.2 Linux Bash Scripting

Bash is a command-line scripting language used to automate Linux administration.

Example:

```bash
#!/bin/bash

echo "Starting DevOps automation"

date
whoami
hostname

echo "Automation completed"
```

Save the script as:

```bash
scripts/hello.sh
```

Make it executable:

```bash
chmod +x scripts/hello.sh
```

Run:

```bash
./scripts/hello.sh
```

### 4.3 Package Management

Ubuntu uses APT to install, update, and remove software.

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install git curl wget -y
```

Windows supports package management through WinGet:

```powershell
winget install Git.Git
```

**Note:** WinGet is a Windows command and should be run in Windows PowerShell or Command Prompt, not directly in Ubuntu.

### 4.4 Container Compatibility

Linux is widely used for container workloads because containers rely on Linux kernel features.

Docker and Kubernetes are commonly used to package, deploy, and manage applications.

### 4.5 Task 1 Conclusion

Linux is generally preferred for many DevOps environments because of its Bash scripting capabilities, powerful command-line utilities, package management, server infrastructure support, and container ecosystem.

Windows is also useful, particularly in organisations that depend on Microsoft technologies, Active Directory, and Windows-based applications.

For general-purpose DevOps engineering, Linux is an excellent choice because of its flexibility, automation capabilities, and widespread adoption in cloud environments.

# 5. Task 2: Configuring Ubuntu with Bash Scripts

## Objective

Use Bash scripts to automate routine Linux administration tasks.

### 5.1 Update Ubuntu Packages

```bash
sudo apt-get update
sudo apt-get upgrade -y
```

Explanation:

- `sudo`: Runs a command with administrator privileges.
- `apt-get update`: Refreshes available package information.
- `apt-get upgrade -y`: Installs available package upgrades.
- `-y`: Automatically confirms installation prompts.

### 5.2 Install Essential DevOps Tools

```bash
sudo apt-get install -y \
git \
curl \
wget \
htop \
ufw \
vim \
unzip \
tree
```

Verify the installations:

```bash
git --version
curl --version
htop --version
```

### 5.3 Create an Automated Setup Script

Navigate to the scripts directory:

```bash
cd ~/linux-devops-lab/scripts
```

Create the file:

```bash
nano setup.sh
```

Add:

```bash
#!/bin/bash

# Linux DevOps Setup Script

set -Eeuo pipefail

LOG="$HOME/linux-devops-lab/logs/setup.log"

mkdir -p "$(dirname "$LOG")"

exec > >(tee -a "$LOG") 2>&1

echo "=================================="
echo "Starting Linux DevOps Setup"
echo "Date: $(date)"
echo "=================================="

echo "Updating package repositories..."
sudo apt-get update

echo "Upgrading system packages..."
sudo apt-get upgrade -y

echo "Installing essential tools..."

sudo apt-get install -y \
    git \
    curl \
    wget \
    htop \
    ufw \
    vim \
    unzip \
    tree

echo "Configuring firewall..."

# Allow SSH before enabling UFW.
# Change this if SSH uses a different port.
sudo ufw allow 22/tcp

sudo ufw --force enable

echo "Firewall status:"
sudo ufw status verbose

echo "=================================="
echo "Linux DevOps Setup Completed"
echo "Date: $(date)"
echo "=================================="
```

Save the file and make it executable:

```bash
chmod +x setup.sh
```

Run:

```bash
./setup.sh
```

### 5.4 Verify Firewall Configuration

```bash
sudo ufw status verbose
```

Expected output:

```text
Status: active

To                         Action
--                         ------
22/tcp                     ALLOW
```
The actual output may include additional firewall rules.

![Screenshot-1](Screenshot-1.png)

**Security note:** If you are connected remotely through SSH, allow the correct SSH port before enabling UFW. Do not assume every server uses port 22. On a local VM, make sure you understand how to recover access if firewall rules block connectivity.

### 5.5 Schedule System Updates Using Cron

Cron allows Linux to execute scheduled tasks automatically.

Create an update script:

```bash
nano ~/linux-devops-lab/scripts/update-system.sh
```

Add:

```bash
#!/bin/bash

set -Eeuo pipefail

LOG="$HOME/linux-devops-lab/logs/update.log"

mkdir -p "$(dirname "$LOG")"

echo "Starting system update: $(date)" >> "$LOG"

sudo apt-get update >> "$LOG" 2>&1
sudo apt-get upgrade -y >> "$LOG" 2>&1

echo "System update completed: $(date)" >> "$LOG"
```

Make executable:

```bash
chmod +x ~/linux-devops-lab/scripts/update-system.sh
```

Open the cron editor:

```bash
crontab -e
```

Example schedule:

```cron
0 0 * * * /home/hpdayo/linux-devops-lab/scripts/update-system.sh
```

This schedules the script to run daily at midnight.

Check scheduled jobs:

```bash
crontab -l
```

![Screenshot-2](Screenshot-2.png)

**Important:** Cron jobs do not have an interactive terminal to request a sudo password. For automatic unattended updates, Ubuntu's `unattended-upgrades` service is generally preferable. Avoid giving a scheduled script unrestricted passwordless sudo privileges.

# 6. Task 3: System Monitoring and Logging

## Objective

Monitor system performance and record CPU, memory, disk, and uptime information.

### 6.1 Install htop

```bash
sudo apt-get install -y htop
```

Start the monitoring tool:

```bash
htop
```

htop displays:

- CPU usage.
- Memory usage.
- Running processes.
- Process IDs.
- System load.
  
![Screenshot-3](Screenshot-3.png)

Press `q` to exit.

### 6.2 Create a System Monitoring Script

Navigate to the scripts directory:

```bash
cd ~/linux-devops-lab/scripts
```

Create:

```bash
nano monitor.sh
```

Add:

```bash
#!/bin/bash

# Linux DevOps System Monitoring

set -Eeuo pipefail

LOG="$HOME/linux-devops-lab/logs/system_metrics.log"

mkdir -p "$(dirname "$LOG")"

echo "Starting system monitoring..."
echo "Logging to: $LOG"

while true; do

    DATE=$(date '+%Y-%m-%d %H:%M:%S')

    # Read initial CPU statistics
    read -r cpu user nice system idle iowait irq softirq steal rest \
        < /proc/stat

    IDLE1=$((idle + iowait))
    TOTAL1=$((user + nice + system + idle + iowait + irq + softirq + steal))

    sleep 1

    # Read CPU statistics again
    read -r cpu user nice system idle iowait irq softirq steal rest \
        < /proc/stat

    IDLE2=$((idle + iowait))
    TOTAL2=$((user + nice + system + idle + iowait + irq + softirq + steal))

    TOTAL_DIFF=$((TOTAL2 - TOTAL1))
    IDLE_DIFF=$((IDLE2 - IDLE1))

    if (( TOTAL_DIFF > 0 )); then
        CPU=$(awk -v t="$TOTAL_DIFF" -v i="$IDLE_DIFF" \
            'BEGIN {printf "%.2f", (t-i)*100/t}')
    else
        CPU="0.00"
    fi

    # Memory usage
    MEM=$(free | awk '/Mem:/ {
        printf "%.2f", $3/$2*100
    }')

    # Root filesystem usage
    DISK=$(df -P / | awk 'NR==2 {print $5}')

    # System uptime
    UPTIME=$(uptime -p)

    echo "$DATE | CPU: ${CPU}% | MEM: ${MEM}% | DISK: ${DISK} | UPTIME: ${UPTIME}" \
        >> "$LOG"

    sleep 59

done
```

Make executable:

```bash
chmod +x monitor.sh
```

### 6.3 Run the Monitoring Script

Start it in the background:

```bash
nohup ./monitor.sh >/dev/null 2>&1 &
```

Check the process:

```bash
pgrep -af monitor.sh
```

View the logs:

```bash
tail -f ~/linux-devops-lab/logs/system_metrics.log
```

Example output:

```text
2026-12-08 16:00:00 | CPU: 12.45% | MEM: 45.20% | DISK: 35% | UPTIME: up 2 hours
2026-12-08 16:01:00 | CPU: 15.30% | MEM: 46.10% | DISK: 35% | UPTIME: up 2 hours
```

Your actual results will differ.

![Screenshot-4](Screenshot-4.png)

Press `CTRL + C` to stop viewing the log.

This does not stop the monitoring process.

To stop the background process:

```bash
pkill -f '[m]onitor.sh'
```

### 6.4 Useful Linux Monitoring Commands

| Command | Purpose |
|---|---|
| `top` | Live process monitoring |
| `htop` | Interactive process monitoring |
| `free -h` | Memory information |
| `df -h` | Disk space |
| `du -sh *` | Directory sizes |
| `uptime` | System uptime and load |
| `ps aux` | Running processes |
| `iostat` | Disk and CPU statistics |
| `journalctl` | System logs |
| `dmesg` | Kernel messages |

Install iostat:

```bash
sudo apt-get install -y sysstat
```

Run:

```bash
iostat -xz 2
```

# 7. Advanced DevOps Exercises

## 7.1 Git Version Control

Git allows developers and DevOps engineers to track changes, manage source code, and collaborate.

Check Git:

```bash
git --version
```

Configure Git identity:

```bash
git config --global user.name "hpdayo"
git config --global user.email "your-email@example.com"
```

Initialise your project repository:

```bash
cd ~/linux-devops-lab
git init
```

Check repository status:

```bash
git status
```

Stage project files:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial Linux DevOps lab project"
```

View commit history:

```bash
git log --oneline
```

Useful Git commands:

| Command | Description |
|---|---|
| `git init` | Initialise a repository |
| `git status` | Check repository status |
| `git add .` | Stage changes |
| `git commit -m "message"` | Save a commit |
| `git log --oneline` | View commit history |
| `git diff` | View unstaged changes |
| `git restore filename` | Discard unstaged changes to a file |
| `git pull` | Retrieve remote changes |
| `git push` | Upload committed changes |

## 7.2 Docker Containerisation

Docker allows applications to run inside isolated containers.

### Step 1: Install Docker

For this Ubuntu lab, install the Ubuntu-packaged Docker Engine:

```bash
sudo apt-get update
sudo apt-get install -y docker.io
```

Start Docker:

```bash
sudo systemctl enable --now docker
```

Check status:

```bash
sudo systemctl status docker
```

### Step 2: Verify Docker

```bash
sudo docker --version
```

Run the test container:

```bash
sudo docker run hello-world
```

Expected output includes:

```text
Hello from Docker!

This message shows that your installation appears to be working correctly.
```

### Step 3: Run an Nginx Container

```bash
sudo docker run -d \
  --name devops-web \
  -p 8080:80 \
  nginx:latest
```

Check running containers:

```bash
sudo docker ps
```

Test the web server:

```bash
curl http://localhost:8080
```

You should receive HTML from the Nginx welcome page.

Open this address in your Ubuntu VM browser:

```text
http://localhost:8080
```

![Screenshot-5](Screenshot-5.png)

### Step 4: Manage the Container

Stop:

```bash
sudo docker stop devops-web
```

Start:

```bash
sudo docker start devops-web
```

Remove:

```bash
sudo docker rm -f devops-web
```

Other useful Docker commands:

| Command | Description |
|---|---|
| `sudo docker ps` | List running containers |
| `sudo docker ps -a` | List all containers |
| `sudo docker images` | List downloaded images |
| `sudo docker pull nginx` | Download an image |
| `sudo docker logs devops-web` | View container logs |
| `sudo docker stop devops-web` | Stop a container |
| `sudo docker rm devops-web` | Remove a container |

**Security note:** Using `sudo docker` is intentional. Membership of the Docker group effectively grants root-level privileges, so understand the security implications before adding users to that group.

## 7.3 systemd Service Management

systemd manages services and background processes in Linux.

Instead of manually starting the monitoring script with `nohup`, configure Ubuntu to manage it.

First, stop any existing `nohup` instance:

```bash
pkill -f '[m]onitor.sh' || true
```

Create a service file:

```bash
sudo nano /etc/systemd/system/devops-monitor.service
```

Add:

```ini
[Unit]
Description=Linux DevOps System Monitoring
After=network.target

[Service]
Type=simple
User=hpdayo
ExecStart=/bin/bash /home/hpdayo/linux-devops-lab/scripts/monitor.sh
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable and start the service:

```bash
sudo systemctl enable --now devops-monitor
```

Check service status:

```bash
sudo systemctl status devops-monitor
```

View service logs:

```bash
sudo journalctl -u devops-monitor -f
```

Manage the service:

```bash
sudo systemctl stop devops-monitor
sudo systemctl start devops-monitor
sudo systemctl restart devops-monitor
sudo systemctl disable devops-monitor
```

## 7.4 Automate Docker Deployment Using Bash

Create:

```bash
nano ~/linux-devops-lab/scripts/deploy.sh
```

Add:

```bash
#!/bin/bash

# Docker Deployment Automation

set -Eeuo pipefail

CONTAINER="devops-web"
IMAGE="nginx:latest"
PORT="8080"

echo "Starting Docker deployment..."

# Check Docker is running
if ! sudo systemctl is-active --quiet docker; then
    echo "Docker is not running."
    exit 1
fi

# Remove previous container if it exists
if sudo docker container inspect "$CONTAINER" >/dev/null 2>&1; then
    echo "Removing previous container..."
    sudo docker rm -f "$CONTAINER"
fi

# Pull the Docker image
echo "Downloading Docker image..."
sudo docker pull "$IMAGE"

# Deploy container
echo "Starting new container..."

sudo docker run -d \
    --name "$CONTAINER" \
    -p "$PORT:80" \
    --restart unless-stopped \
    "$IMAGE"

# Verify deployment
echo "Checking container..."

sudo docker ps --filter "name=$CONTAINER"

echo "Deployment completed!"
echo "Application: http://localhost:$PORT"
```

Make executable:

```bash
chmod +x ~/linux-devops-lab/scripts/deploy.sh
```

Run:

```bash
~/linux-devops-lab/scripts/deploy.sh
```

Test:

```bash
curl -I http://localhost:8080
```

Expected result:

```text
HTTP/1.1 200 OK
Server: nginx
```

This exercise demonstrates a basic deployment automation workflow.

# 8. Final Project Structure

After completing the exercises, your directory should resemble:

```text
linux-devops-lab/
│
├── README.md
│
├── scripts/
│   ├── hello.sh
│   ├── system-info.sh
│   ├── variables.sh
│   ├── file-check.sh
│   ├── setup.sh
│   ├── update-system.sh
│   ├── monitor.sh
│   └── deploy.sh
│
├── logs/
│   ├── setup.log
│   ├── update.log
│   └── system_metrics.log
│
├── config/
│
├── devops-project/
│   ├── linux.txt
│   ├── linux_backup.txt
│   ├── bash_script.txt
│   └── docker.txt
│
└── practice/
```

Inspect the project:

```bash
tree ~/linux-devops-lab
```

![Screenshot-6](Screenshot-6.png)

## Learning Outcomes

Upon completing this lab, you should understand the following:

| Skill | Learning Outcome |
|---|---|
| Linux administration | Managing Ubuntu systems |
| Bash scripting | Automating repetitive tasks |
| Package management | Installing and updating software |
| Firewall management | Securing Linux servers with UFW |
| Cron | Scheduling automated jobs |
| Monitoring | Tracking CPU, memory, and disk usage |
| Logging | Recording system performance |
| Git | Managing project versions |
| Docker | Running applications in containers |
| systemd | Managing background services |
| Deployment | Automating application deployment |

## Conclusion

This Linux DevOps Lab provides practical experience with essential Linux administration and automation techniques.

Through these exercises, you will gain experience with Bash scripting, package management, firewall configuration, monitoring, logging, Git version control, Docker containerisation, and systemd service management.
