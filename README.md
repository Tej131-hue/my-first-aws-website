# My First AWS Website

A simple static website hosted on an AWS EC2 instance using Apache Web Server and version-controlled with GitHub.

## 📌 Project Overview

This project demonstrates the fundamentals of cloud computing and web hosting using Amazon Web Services (AWS). A Linux-based EC2 instance was launched, Apache HTTP Server was installed and configured, and a basic HTML webpage was deployed.

The project was also uploaded to GitHub for version control and collaboration purposes.

**LIVE DEMO: https://tej131-hue.github.io/my-first-aws-website/

## 🚀 Features

- AWS EC2 Instance Deployment
- Apache HTTP Server Installation
- Static Website Hosting
- GitHub Version Control
- Beginner-Friendly Cloud Project

## 🛠️ Technologies Used

- AWS EC2
- Amazon Linux 2023
- Apache HTTP Server (httpd)
- HTML
- GitHub

## 📂 Project Structure

```text
.
├── index.html
└── README.md
```

## ⚙️ Setup Steps

### 1. Launch EC2 Instance

- Create an EC2 instance
- Select Amazon Linux 2023
- Choose t2.micro instance type
- Configure Security Group:
  - SSH (Port 22)
  - HTTP (Port 80)

### 2. Install Apache

```bash
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
```

### 3. Create Website

```bash
cd /var/www/html
sudo nano index.html
```

Example content:

```html
<h1>Hello, I am Tejaswini 🚀</h1>
<p>This is my first AWS server.</p>
```

### 4. Access Website

Open the EC2 Public IPv4 Address in a browser:

```text
http://<public-ip>
```

## 🎯 Learning Outcomes

Through this project, I learned:

- Basics of AWS EC2
- Linux server management
- Apache web server configuration
- Cloud-based website hosting
- GitHub repository management
- Public and private IP concepts
- Security groups and network access

## 📸 Output

Successfully deployed and hosted a static webpage on AWS EC2 and published the source code on GitHub.

## 👩‍💻 Author

**Tejaswini S L**

Cloud Computing Enthusiast | AWS Learner | Engineering Student

---

⭐ This project marks my first step into cloud computing and web hosting using AWS.
