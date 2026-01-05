If you try to install Docker on a GCP instance using docker instance and it fails ie, if it gives the 
above error. 
Install Docker from Ubuntu's official repository (not Docker's repository). 
Docker Installation Troubleshooting Guide 
Problem Overview 
When installing Docker on Ubuntu (particularly newer or development releases), you may 
encounter 404 errors when trying to fetch packages from Docker's official repository. This 
typically manifests as: 
E: Failed to fetch 
https://download.docker.com/linux/ubuntu/dists/[VERSION]/pool/stable/amd64/containerd.io_[V
ERSION].deb  404  Not Found 
E: Unable to locate package containerd.io 
Root Causes 
1. Unsupported Ubuntu Version: Docker's official repository may not have packages for 
very new Ubuntu releases (e.g., development versions like "Plucky" 25.04) 
2. Repository Mismatch: The configured repository doesn't match your system version 
3. Package Version Unavailable: The specific package version referenced doesn't exist 
on Docker's servers 
4. Partial Installation: Previous failed installation attempts leave broken package 
dependencies 
Solution: Install Docker from Ubuntu's Repository 
Ubuntu maintains its own Docker packages that are stable, tested, and compatible with all 
Ubuntu versions. 
Step-by-Step Installation 
1. Clean Up Existing Docker Installations 
# Remove any existing Docker packages 
sudo apt-get purge -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin 
docker-compose-plugin docker-ce-rootless-extras docker.io 
# Remove Docker repository configuration 
sudo rm -f /etc/apt/sources.list.d/docker.list 
sudo rm -f /etc/apt/keyrings/docker.asc 
# Remove Docker data directories (optional - only if you want a completely fresh start) 
sudo rm -rf /var/lib/docker 
sudo rm -rf /var/lib/containerd 
# Clean up package manager 
sudo apt-get autoremove -y 
sudo apt-get autoclean 
2. Install Docker from Ubuntu Repository 
# Update package lists 
sudo apt-get update 
# Install Docker and Docker Compose from Ubuntu's repository 
sudo apt-get install -y docker.io docker-compose-v2 
# Verify installation 
docker --version 
docker compose version 
3. Configure Docker Service 
# Enable Docker to start on boot 
sudo systemctl enable docker 
# Start Docker service 
sudo systemctl start docker 
# Check Docker service status 
sudo systemctl status docker 
4. Add User to Docker Group (Optional but Recommended) 
This allows you to run Docker commands without sudo: 
# Add current user to docker group 
sudo usermod -aG docker $USER 
# Verify group membership 
groups $USER 
Important: After adding yourself to the docker group, you need to log out and log back in (or 
start a new SSH session) for the changes to take effect. 
5. Test Docker Installation 
# Test with hello-world container (use sudo if you haven't logged out/in yet) 
sudo docker run hello-world 
# After logging out and back in, you can run without sudo: 
docker run hello-world 
Alternative: Install from Docker's Repository (For Stable 
Ubuntu Releases) 
If you're using a stable Ubuntu LTS release (like 20.04, 22.04, or 24.04), you can try installing 
from Docker's official repository: 
Method 1: Using Docker's Convenience Script 
# Download and run Docker's installation script 
curl -fsSL https://get.docker.com -o get-docker.sh 
sudo sh get-docker.sh 
# Add user to docker group 
sudo usermod -aG docker $USER 
Method 2: Manual Repository Setup 
# Install prerequisites 
sudo apt-get update 
sudo apt-get install -y ca-certificates curl gnupg 
# Add Docker's GPG key 
sudo install -m 0755 -d /etc/apt/keyrings 
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o 
/etc/apt/keyrings/docker.gpg 
sudo chmod a+r /etc/apt/keyrings/docker.gpg 
# Add Docker repository (replace 'noble' with your Ubuntu codename if different) 
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] 
https://download.docker.com/linux/ubuntu noble stable" | sudo tee 
/etc/apt/sources.list.d/docker.list > /dev/null 
# Update and install 
sudo apt-get update 
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin 
docker-compose-plugin 
To find your Ubuntu codename: 
lsb_release -cs 
Common codenames: 
● Ubuntu 24.04 LTS: noble 
● Ubuntu 22.04 LTS: jammy 
● Ubuntu 20.04 LTS: focal 
Troubleshooting Common Issues 
Issue: "docker: command not found" 
Solution: Docker isn't installed or isn't in your PATH. 
# Verify Docker is installed 
dpkg -l | grep docker 
# If not installed, follow installation steps above 
Issue: "permission denied while trying to connect to the Docker daemon 
socket" 
Solution: You need to either use sudo or add your user to the docker group. 
# Add user to docker group 
sudo usermod -aG docker $USER 
# Log out and log back in, then test 
docker run hello-world 
Issue: "Cannot connect to the Docker daemon" 
Solution: Docker service isn't running. 
# Start Docker service 
sudo systemctl start docker 
# Enable it to start on boot 
sudo systemctl enable docker 
# Check status 
sudo systemctl status docker 
Issue: "apt --fix-broken install" errors 
Solution: Clean up broken packages. 
# Fix broken dependencies 
sudo apt --fix-broken install 
# If that doesn't work, remove problematic packages 
sudo dpkg --remove --force-remove-reinstreq docker-ce docker-ce-cli containerd.io 
# Then reinstall 
sudo apt-get update 
sudo apt-get install -y docker.io 
Comparison: Docker.io vs Docker CE 
Feature 
Source 
docker.io (Ubuntu) 
Ubuntu repositories 
docker-ce (Docker Official) 
Docker's official repository 
Compatibility Always compatible with Ubuntu May lag for new Ubuntu versions 
Updates 
Version 
Stability 
Installation 
Follows Ubuntu release cycle 
Slightly older stable version 
Highly tested for Ubuntu 
Simple, no extra repositories 
More frequent updates 
Latest stable version 
May have compatibility issues 
Requires repository setup 
Recommendation: For most users, especially on newer Ubuntu versions, use docker.io 
from Ubuntu's repository. It's simpler, more stable, and avoids repository compatibility issues. 
Verification Checklist 
After installation, verify everything works: 
# Check Docker version 
docker --version 
# Check Docker Compose version 
docker compose version 
# Check Docker service status 
sudo systemctl status docker 
# Run test container 
docker run hello-world 
# Check running containers 
docker ps 
# Check Docker info 
docker info 
Quick Reference Commands 
# Start Docker 
sudo systemctl start docker 
# Stop Docker 
sudo systemctl stop docker 
# Restart Docker 
sudo systemctl restart docker 
# View Docker logs 
sudo journalctl -u docker 
# Remove all containers 
docker rm $(docker ps -aq) 
# Remove all images 
docker rmi $(docker images -q) 
# Prune system (remove unused data) 
docker system prune -a 
Additional Resources 
● Ubuntu Docker Documentation: https://docs.docker.com/engine/install/ubuntu/ 
● Docker Documentation: https://docs.docker.com/ 
● Ubuntu Packages: https://packages.ubuntu.com/ 
Notes 
● Always use docker.io package for development versions of Ubuntu 
● For production environments on stable Ubuntu LTS, either option works well 
● Keep Docker updated: sudo apt-get update && sudo apt-get upgrade 
docker.io 
● Back up your containers and volumes before major updates 