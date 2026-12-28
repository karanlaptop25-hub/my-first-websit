# End-to-End Automated Website Deployment (CI/CD Pipeline)

## 🚀 Project Overview
This project demonstrates a fully automated CI/CD pipeline using **GitHub, Jenkins, Docker, Nginx, and AWS EC2**. Whenever code is pushed to GitHub, Jenkins automatically triggers a build, creates a Docker image, and deploys the updated website to an AWS EC2 instance.

## 🛠️ Tools & Technologies Used
- **Source Control:** Git & GitHub
- **CI/CD Automation:** Jenkins (with Poll SCM)
- **Containerization:** Docker & Nginx
- **Cloud Infrastructure:** AWS EC2 (Linux)

## ⚙️ Troubleshooting Done
- Resolved Jenkins Built-In Node offline issue by cleaning `/tmp` disk space threshold.
- Fixed Docker permission error (`unix:///var/run/docker.sock`) by adding the `jenkins` user to the Docker group.
- Configured EC2 Security Groups for HTTP (Port 80) and Jenkins (Port 8080).

## ✅ Result
Successfully verified automatic deployment by updating `index.html` (`Updated by Karan - Auto Deployment v2`) on GitHub and confirming the live update on the EC2 public IP.

---

## 📸 Project Screenshots

### 1. Live Website (Auto-Deployment Verified)
![Live Website](01-live-website.jpg)

### 2. Jenkins Dashboard (Build History)
![Jenkins Dashboard](02-jenkins-dashboard.jpg)

### 3. Jenkins Console Output (Build SUCCESS)
![Jenkins Console Output](03-jenkins-console-output.jpg)

### 4. GitHub Repository
![GitHub Repository](04-github-repository.jpg)
