# 🚀 Automated Full-Stack CI/CD Pipeline (Flask + Express + Jenkins + PM2 on AWS EC2)

[![AWS EC2](https://img.shields.io/badge/AWS-EC2%20(t3.small)-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/ec2/)
[![Jenkins](https://img.shields.io/badge/Jenkins-2.580.3-D24939?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![PM2](https://img.shields.io/badge/PM2-Process%20Manager-2B037A?style=for-the-badge&logo=pm2&logoColor=white)](https://pm2.keymetrics.io/)
[![Flask](https://img.shields.io/badge/Flask-Python%203-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Express.js](https://img.shields.io/badge/Express.js-Node.js%2020-404D59?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/)

An end-to-end **Continuous Integration & Continuous Deployment (CI/CD)** implementation that automatically builds, syncs, and deploys a **Flask REST API backend** and a modern **Express.js frontend** on an AWS EC2 instance whenever code is pushed to GitHub.

---

## ✨ Key Features

- **🔄 Zero-Touch Auto-Deployment:** Pushing to the `main` branch triggers a GitHub Webhook that automatically runs the corresponding Jenkins Pipeline and reloads the app via PM2.
- **🎨 Modern Interactive Frontend (Express.js):**
  - Dark **Glassmorphic UI** with responsive layout and live deployment badge (`CI/CD v2`).
  - **Shimmer Skeleton Loader** on initial page load and during form submission.
  - **Magnetic Submit Button** that smoothly tracks cursor movement on hover.
- **⚡ Production-Ready Process Management:** Both applications run under **PM2** with automatic restarts, memory/CPU monitoring, and `jenkins` user deployment permissions.
- **🛡️ Hardened Cloud Networking:** Custom AWS Security Group exposing only required application ports (`3000`, `5000`, `8080`) while restricting SSH (`22`) to a single admin IP.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    Dev[👨‍💻 Developer\ngit push origin main] -->|Push Event| GH[🐙 GitHub Repositories\nFlask & Express]
    GH -->|POST /github-webhook/| JK[⚙️ Jenkins Server\nPort 8080]
    
    subgraph AWS EC2 [☁️ AWS EC2 Instance - Ubuntu 26.04 LTS]
        JK -->|1. Checkout main\n2. rsync & install deps| APP[/home/ubuntu/apps/]
        JK -->|3. sudo -u ubuntu pm2 reload| PM2[🔄 PM2 Process Manager]
        PM2 --> EXP[🌐 Express Frontend\nPort 3000]
        PM2 --> FLK[🐍 Flask Backend\nPort 5000]
        EXP -->|POST /submit| FLK
    end

    User[🌍 End User Browser] -->|HTTP :3000| EXP
    User -->|HTTP :5000| FLK
```

---

## 📦 Repositories & Infrastructure Summary

| Component | Details |
| :--- | :--- |
| **Frontend Repository** | [`Satyamkw123456/express-cicd-satyam`](https://github.com/Satyamkw123456/express-cicd-satyam) |
| **Backend Repository** | [`Satyamkw123456/flask-cicd-satyam`](https://github.com/Satyamkw123456/flask-cicd-satyam) |
| **AWS Region & Instance** | `ap-southeast-2` (Sydney) • `t3.small` (2 vCPU, 2 GiB RAM, 20 GiB EBS) |
| **Runtime Versions** | Python 3 (`venv`), Node.js `v20.20.2`, OpenJDK `21`, Jenkins `2.580.3` |
| **Inbound Security Rules** | `22` (SSH - Admin IP), `3000` (Express), `5000` (Flask), `8080` (Jenkins) |

---

## 🛠️ Interactive Step-by-Step Deployment Guide

Click any section below to expand the exact commands used to provision the server and pipelines.

<details>
<summary><b>Step 1: Provision AWS EC2 & Install Base Stack</b></summary>

1. Launch an **Ubuntu 26.04 LTS** `t3.small` instance with **20 GiB** storage and inbound rules for ports `22`, `3000`, `5000`, and `8080`.
2. Connect via SSH:
   ```bash
   ssh -o ServerAliveInterval=60 -i ~/.ssh/jenkins-cicd-v2.pem ubuntu@<EC2_PUBLIC_IP>
   ```
3. Install Git, Python, Node.js 20, PM2, and OpenJDK 21:
   ```bash
   sudo apt update && sudo apt install -y git python3-pip python3-venv curl rsync fontconfig openjdk-21-jre
   curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
   sudo apt install -y nodejs
   sudo npm install -g pm2
   ```

</details>

<details>
<summary><b>Step 2: Clone & Start Flask and Express with PM2</b></summary>

```bash
mkdir -p /home/ubuntu/apps && cd /home/ubuntu/apps
git clone https://github.com/Satyamkw123456/flask-cicd-satyam.git flask-app
git clone https://github.com/Satyamkw123456/express-cicd-satyam.git express-app

# Start Flask Backend (Port 5000)
cd /home/ubuntu/apps/flask-app
python3 -m venv venv && ./venv/bin/pip install --upgrade pip && ./venv/bin/pip install -r requirements.txt
pm2 start "$PWD/venv/bin/python" --name flask-app --cwd "$PWD" -- app.py

# Start Express Frontend (Port 3000)
cd /home/ubuntu/apps/express-app
npm ci --omit=dev || npm install --omit=dev
pm2 start index.js --name express-app --cwd "$PWD"

# Save process list & verify
pm2 save && pm2 status
```

</details>

<details>
<summary><b>Step 3: Install Jenkins (2026 Signing Key) & Configure Permissions</b></summary>

1. Install Jenkins using the official 2026 GPG key:
   ```bash
   sudo wget -O /usr/share/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
   echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
   sudo apt update && sudo apt install -y jenkins
   sudo systemctl enable --now jenkins
   ```
2. Grant Jenkins ownership of `/home/ubuntu/apps` and passwordless PM2 reload permissions:
   ```bash
   sudo usermod -aG ubuntu jenkins
   sudo chown -R jenkins:ubuntu /home/ubuntu/apps
   sudo chmod -R g+rwX /home/ubuntu/apps
   echo "jenkins ALL=(ubuntu) NOPASSWD: /usr/bin/pm2" | sudo tee /etc/sudoers.d/jenkins-pm2
   sudo chmod 440 /etc/sudoers.d/jenkins-pm2
   sudo systemctl restart jenkins
   ```
3. Retrieve the initial unlock password and open `http://<EC2_PUBLIC_IP>:8080`:
   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```

</details>

<details>
<summary><b>Step 4: Configure Jenkins Pipelines & GitHub Webhooks</b></summary>

1. **Create Two Pipeline Jobs** (`flask-cicd-pipeline` and `express-cicd-pipeline`):
   - **Triggers:** Check `GitHub hook trigger for GITScm polling`.
   - **Definition:** `Pipeline script from SCM` → `Git` → Repo URL.
   - **Branch Specifier:** `*/main`
   - **Script Path:** `Jenkinsfile`
2. **Add GitHub Webhooks** in both repositories (`Settings → Webhooks → Add webhook`):
   - **Payload URL:** `http://<EC2_PUBLIC_IP>:8080/github-webhook/`
   - **Content type:** `application/json`
   - **Events:** `Just the push event` → **Active**

</details>

---

## 🧩 Engineering Challenges & Fixes

<details>
<summary><b>1. Jenkins APT Key Rotation (NO_PUBKEY Error)</b></summary>

- **Issue:** Installing with `jenkins.io-2023.key` failed signature verification.
- **Fix:** Switched to `https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key`.

</details>

<details>
<summary><b>2. Jenkins Startup Failure on Java 17</b></summary>

- **Issue:** Jenkins `2.580.3` exited immediately with `status=1/FAILURE` on OpenJDK 17.
- **Fix:** Installed `openjdk-21-jre` and updated the default Java alternative.

</details>

<details>
<summary><b>3. Built-In Node Marked Offline (Free Temp Space)</b></summary>

- **Issue:** Ubuntu mounts `/tmp` in RAM (~947 MiB on a 2 GiB `t3.small`), tripping Jenkins' default `1 GiB` Free Temp Space threshold.
- **Fix:** Adjusted **Configure Node Monitors → Free Temp Space** to prevent automatic offline marking (and optionally added a 2 GB swap file).

</details>

<details>
<summary><b>4. Branch Mismatch & rsync Exit Code 23</b></summary>

- **Issue:** Default Jenkins jobs looked for `*/master` instead of `*/main`, and `rsync -a` failed with `chgrp: Operation not permitted`.
- **Fix:** Updated Branch Specifier to `*/main` and applied `sudo chown -R jenkins:ubuntu /home/ubuntu/apps` with `chmod -R g+rwX`.

</details>

---

## ✅ Verification & Cost-Reduction Cleanup Checklist

### Live Verification
- [x] `http://<EC2_PUBLIC_IP>:3000` loads the dark glassmorphic form with skeleton loader & magnetic submit button.
- [x] `http://<EC2_PUBLIC_IP>:5000` returns `{"message": "Flask Backend is running!"}`.
- [x] Form submission on `:3000/submit` displays JSON confirmation from Flask.
- [x] `pm2 status` shows both `express-app` and `flask-app` as `online` under `user: jenkins`.
- [x] Both `express-cicd-pipeline` and `flask-cicd-pipeline` show green builds on Jenkins.

### AWS Teardown (Stop Billing)
- [ ] **EC2 → Instances:** Terminate all running/stopped EC2 instances (stopping still incurs EBS storage charges).
- [ ] **EC2 → Volumes:** Confirm `0` unattached (`Available`) EBS volumes remain.
- [ ] **EC2 → Elastic IPs:** Confirm `0` unassociated Elastic IPs remain.

---

<p align="center">
  Built & Automated by <b>Satyam Wagaskar</b>
</p>