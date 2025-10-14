# 🧩 AWS EC2 Hardening + CI/CD Lab

## 🎯 Objective
This lab demonstrates how to securely deploy and configure an Amazon EC2 instance running Nginx using security best practices. It also lays the groundwork for future CI/CD pipeline integration using GitHub Actions or AWS CodePipeline.

---

## 🧠 Lab Overview
You will:
1. Create an EC2 key pair for secure SSH access.
2. Create a locked-down security group that restricts SSH and HTTP access to your IP.
3. Deploy a t2.micro instance using Amazon Linux 2023 (Free Tier).
4. Install and configure Nginx to serve a web page.
5. Verify connectivity via browser using your public IP.

---

## ⚙️ Configuration Details

| Setting | Value |
|----------|--------|
| Instance Name | ec2-nginx-lab |
| Instance Type | t2.micro (Free Tier Eligible) |
| AMI | Amazon Linux 2023 (x86_64) |
| Key Pair | ec2-web-key |
| Security Group | web-locked-sg |
| Allowed Inbound Ports | 22 (SSH), 80 (HTTP) |
| Source IP | 73.239.111.112/32 |
| Public IPv4 Address | 18.116.117.2 |

---

## 🛠️ Step-by-Step Instructions

### 1. Create EC2 Key Pair
- Go to EC2 → Key Pairs → Create key pair.
- Name: `ec2-web-key`
- Type: RSA
- Save the `.pem` file securely. You’ll use it for SSH.

---

### 2. Create Locked-Down Security Group
- Name: `web-locked-sg`
- Description: Locked-down SG for EC2 web + SSH access from my IP only.
- VPC: Default or chosen VPC.

**Inbound Rules:**
| Type | Protocol | Port | Source | Description |
|------|-----------|-------|---------|--------------|
| SSH | TCP | 22 | 73.239.111.112/32 | Allow SSH only from my IP |
| HTTP | TCP | 80 | 73.239.111.112/32 | Allow HTTP only from my IP for testing |

**Outbound:** Allow all (default)

Screenshots:
- `inbound-rules.png`
- `security-group-created.png`

---

### 3. Launch EC2 Instance
- EC2 → Instances → Launch Instance
- Name: `ec2-nginx-lab`
- AMI: Amazon Linux 2023 (x86_64)
- Instance Type: `t2.micro`
- Key Pair: `ec2-web-key`
- Security Group: `web-locked-sg`
- Launch instance.

Screenshot:
- `ec2-instance-running.png`

---

### 4. Connect and Configure
SSH into your instance:
```bash
chmod 400 ec2-web-key.pem
ssh -i ec2-web-key.pem ec2-user@18.116.117.2
sudo yum update -y
sudo amazon-linux-extras enable nginx1
sudo yum install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
echo "EC2 + Nginx is live 🎉" | sudo tee /usr/share/nginx/html/index.html

---

✅ **How to add it in WSL:**
```bash
cd ~/projects/aws-ec2-hardening-cicd-lab
nano README.md

