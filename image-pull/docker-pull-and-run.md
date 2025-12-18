Docker Environment Setup & Image Pull Guide

This guide covers setting up Docker on Linux and Windows, and the process of pulling/building the required stack (Laravel, Next.js, MySQL, Nginx).

1. Installation & Requirements

For Windows (The "Documentation" Way)

WSL 2 Installation: Open PowerShell as Administrator and run:

wsl --install


Restart your computer after this.

Docker Desktop:

Download the installer from the Official Docker Website.

Run the .exe and ensure the "Use WSL 2 instead of Hyper-V" option is checked.

Configuration:

Open Docker Desktop Settings.

Go to General > Ensure "Use the WSL 2 based engine" is active.

Go to Resources > WSL Integration > Enable it for your default distro (e.g., Ubuntu).

For Linux (Ubuntu/Debian)

Run the following commands to install the latest Docker Engine:

# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository to Apt sources:
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] [https://download.docker.com/linux/ubuntu](https://download.docker.com/linux/ubuntu) \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin


2. Pulling and Building the Stack

Once Docker is installed, follow these steps to pull all necessary base images and build your multi-stage containers.

Step 1: Create the Project Structure

Ensure your directory looks like this:

project-root/
├── backend-api/ (Laravel files)
├── book-shop/   (Next.js files)
└── docker-compose.yml


Step 2: The "Pull & Build" Command

docker pull <dockerhub-username>/<image-name>:<tag>
docker pull sheikhsohag/custom-nginx:latest


Run this command in your terminal (PowerShell for Windows, Bash for Linux) inside the project-root:

docker-compose up -d --build


What this command does:

Pulls Base Images: It automatically downloads the official images from Docker Hub:

php:8.2-fpm-alpine (for Laravel)

node:18-alpine (for Next.js)

nginx:alpine (for the web server)

mysql:8.0 (for the database)

composer:latest (for PHP dependencies)

Executes Multi-Stage Builds: It runs the logic in your Dockerfiles to build your application code into small, production-ready images.

Starts Containers: It launches all services in the background (-d).

Step 3: Verification

Check if all images were pulled and containers are running:

docker ps
docker images


3. Maintenance Commands

Action

Command

Stop and Remove

docker-compose down

Pull latest base images

docker-compose pull

View Logs

docker-compose logs -f

Force Rebuild

docker-compose build --no-cache