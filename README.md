# AWS Application Load Balancer (ALB) Demo

## 📌 Project Overview

This project demonstrates the implementation of an AWS Application Load Balancer (ALB) to distribute incoming HTTP traffic across multiple Amazon EC2 instances.

The objective of this project is to understand how AWS Load Balancing improves application availability, fault tolerance, and scalability by routing requests to healthy backend servers.

---

## 🏗️ Architecture

```

                 Internet
                      │
                      ▼
      Application Load Balancer (ALB)
                      │
         ┌────────────┴────────────┐
         ▼                         ▼
    EC2 Instance 1           EC2 Instance 2
      Apache Web               Apache Web

```

---

## 🛠 AWS Services Used

- Amazon EC2
- Application Load Balancer (ALB)
- Target Groups
- Security Groups
- Amazon VPC
- Amazon Linux 2

---

## 🚀 Implementation Steps

### 1. Launch EC2 Instances

- Created two Amazon EC2 instances.
- Installed and configured Apache Web Server.
- Created custom web pages to identify each server.

### 2. Configure Security Groups

Allowed:

| Protocol | Port | Purpose |
|-----------|---------|---------|
| SSH | 22 | Remote Access |
| HTTP | 80 | Web Traffic |

### 3. Create Target Group

- Created a Target Group.
- Registered both EC2 instances.
- Verified health check status.

### 4. Create Application Load Balancer

- Configured an internet-facing ALB.
- Attached the target group.
- Enabled HTTP listener on port 80.

### 5. Validate Traffic Distribution

- Accessed the ALB DNS endpoint.
- Verified traffic routing between backend instances.
- Confirmed healthy target status.

---

## 📊 Results

✅ Successfully distributed incoming traffic across multiple EC2 instances.

✅ Verified target health checks.

✅ Demonstrated high availability and load balancing concepts.

---

## 🎯 Key Learnings

- Application Load Balancer Architecture
- Target Groups and Health Checks
- Traffic Distribution
- High Availability Concepts
- AWS Networking Fundamentals
- Security Group Configuration

---

## 🔮 Future Enhancements

- Auto Scaling Group Integration
- HTTPS using SSL/TLS Certificates
- Route 53 Domain Integration
- CloudWatch Monitoring
- Multi-AZ Deployment

---

## 👨‍💻 Author

Umar Shaikh

AWS Certified Solutions Architect – Associate

LinkedIn:
https://www.linkedin.com/in/umarshaikh1822

GitHub:
https://github.com/umarshaikh36
