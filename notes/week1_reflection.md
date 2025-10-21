# Week 1 Reflection – AWS Cloud Security Journey

## Overview
Week 1 focused on building a strong foundation in AWS security.  
Each day introduced a new layer of protection — from identity management to logging and automated threat detection.  
By the end of the week, I developed a deeper understanding of how core AWS services work together to secure cloud environments.

---

## Labs Completed

| Day | Focus | Key Takeaway |
|-----|--------|---------------|
| **1** | AWS Account Setup | Created a secure account structure using IAM admin users and billing alerts instead of root credentials. |
| **2** | IAM Basics | Practiced least-privilege principles by creating groups, users, and custom policies. |
| **3** | EC2 Hardening | Locked down inbound/outbound traffic and secured SSH access with key pairs and security groups. |
| **4** | CloudTrail | Enabled centralized event logging to capture all account activity for auditing and investigation. |
| **5** | S3 Security | Implemented encryption, private bucket policies, and versioning to protect stored data. |
| **6** | GuardDuty | Enabled AWS threat detection to automatically identify suspicious activity and potential compromises. |

---

## What I Learned
- **IAM** is the foundation of all AWS security — controlling who can access what is the first defense layer.
- **CloudTrail** provides complete visibility into every API call, which is essential for audits and incident response.
- **GuardDuty** showed me how AWS automates threat detection using CloudTrail logs, VPC Flow Logs, and DNS data.
- **EC2 and S3 security** taught me that small configuration mistakes (like open ports or public buckets) can create massive vulnerabilities.
- Security in AWS is not about one service — it’s about how they all integrate to create layered protection.

---

## Why It Matters
This week helped me understand the **core pillars of cloud security**:
1. **Identity & Access (IAM)** – Control permissions and enforce least privilege.  
2. **Visibility (CloudTrail & S3 Logs)** – Know what’s happening in your environment.  
3. **Detection (GuardDuty)** – Identify threats automatically before they escalate.

Building this foundation prepares me to start adding **automation, alerts, and response systems** in Week 2.

---

## Confidence Level
| Service | Confidence | Notes |
|----------|-------------|--------|
| IAM | 🟢 Strong | Comfortable creating users, groups, and policies. |
| CloudTrail | 🟡 Moderate | Understand logging basics, want to learn deeper query analysis. |
| S3 Security | 🟢 Strong | Confident managing permissions, encryption, and versioning. |
| GuardDuty | 🟡 Learning | Need more practice interpreting findings and integrating alerts. |

---

## Challenges Faced
- Remembering when to use the **root account vs IAM admin**.
- Fine-tuning IAM policies without over-granting permissions.
- Interpreting the meaning of GuardDuty’s sample findings.

---

## Next Steps (Week 2 Preview)
- Connect **GuardDuty findings to SNS** for real-time alerts.  
- Create **CloudWatch Alarms** and begin **automation testing**.  
- Strengthen **AWS CLI and GitHub documentation** workflow.  
- Begin small-scale **incident response simulations**.

---

## Final Thoughts
Completing Week 1 gave me confidence in navigating the AWS Console and understanding the logic behind security configurations.  
I now see how visibility and automation are the key next steps toward becoming a capable cloud security professional.  
The foundation is built — now it’s time to make it intelligent and responsive.
