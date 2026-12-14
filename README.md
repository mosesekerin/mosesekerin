<p align="center">
  <img src="asset/Github_Banner.png" alt="GitHub Banner" width="100%">
</p>

---

# 👋 Hi, I'm Ekerin Oluwatimileyin Moses

🚀 **DevOps Engineer | Cloud Engineer | AWS Certified Solutions Architect – Associate**

I build production-ready cloud platforms that make deploying, operating, and securing applications reliable and repeatable.

My work spans Infrastructure as Code, CI/CD automation, containerization, observability, and cloud security—transforming manual operations into automated engineering systems.

---

# ⭐ Flagship Projects

Together, these two projects demonstrate a complete production workflow—from provisioning cloud infrastructure to deploying and operating applications on top of it.

---

## 🏗️ [Cloud Infrastructure Platform](https://github.com/mosesekerin/hng-infrastructure)

Designed and automated a production-ready AWS environment using Terraform and GitHub Actions.

This project provisions and manages cloud infrastructure as code while enabling automated infrastructure updates, secure authentication, monitoring, centralized logging, HTTPS, and operational visibility.

## Architecture At a Glance

<p align="center">
  <img src="asset/Cloud_Infrastructure_Platform.png" alt="GitHub Banner" width="100%">
</p>

### Highlights

- ☁️ AWS Infrastructure as Code with Terraform
- 🔄 GitHub Actions Infrastructure Pipeline
- 🔐 GitHub OIDC Authentication
- 🌐 HTTPS with Nginx & Route53
- 📊 Prometheus Monitoring
- 📈 Grafana Dashboards
- 📝 Loki Centralized Logging
- 🗄️ Remote Terraform State

**Tech:** AWS • Terraform • GitHub Actions • Prometheus • Grafana • Loki • Nginx

---

## 🚀 [Application Delivery Platform](https://github.com/mosesekerin/job-queue-microservices)

Built and deployed a production-style microservices application onto the infrastructure platform above.

The project demonstrates how applications move from source code to production through automated testing, containerization, security scanning, deployment, monitoring, and operational troubleshooting.

## Architecture At a Glance

<p align="center">
  <img src="asset/Application_Delivery_Platform.png" alt="Architectural Image" width="100%">
</p>

### Highlights

- 🐳 Multi-container Docker Architecture
- 🚀 Six-stage GitHub Actions CI/CD
- 📦 Rolling Deployments
- 🔐 Trivy Security Scanning
- 📊 Production Monitoring
- 🔍 Real Production Incident Debugging

**Tech:** Docker • FastAPI • Redis • GitHub Actions • Linux

---

# 🏗 How I Build Production Systems

Rather than treating my repositories as isolated projects, I build them as different stages of a production engineering workflow.

Starting with cloud infrastructure, I automate deployments, operate and observe running systems, strengthen security, and continuously improve the platform through automation and documentation.

```mermaid
flowchart LR

    A["🏗 Provision"] --> B["🚀 Deploy"]
    B --> C["📊 Observe"]
    C --> D["🔒 Secure"]
    D --> E["⚙ Automate"]
    E --> F["📚 Learn & Improve"]

    subgraph Provision
        P1["Cloud Infrastructure Platform"]
    end

    subgraph Deploy
        P2["Job Queue Microservices"]
        P3["End To End DevOps Pipeline"]
        P4["Daily Stewardship Bot"]
    end

    subgraph Observe
        P5["Prometheus"]
        P6["Grafana"]
        P7["Loki"]
    end

    subgraph Secure
        P8["Anomaly Detection"]
    end

    subgraph Reliable
        P9["SwiftDeploy"]
        P10["DevOps Sandbox"]
    end

    subgraph Learn
        P11["Engineering Notes"]
    end

    P1 --> P2
    P2 --> P5
    P5 --> P8
    P8 --> P9
    P9 --> P11

    click P1 "https://github.com/mosesekerin/hng-infrastructure" "Open Repository"
    click P2 "https://github.com/mosesekerin/job-queue-microservices" "Open Repository"
    click P3 "https://github.com/mosesekerin/End-to-End-DevOps-Pipeline-Evolution-" "Open Repository"
    click P4 "https://github.com/mosesekerin/daily-stewardship-bot" "Open Repository"
    click P8 "https://github.com/mosesekerin/Real-time-anomaly-detection-engine" "Open Repository"
    click P9 "https://github.com/mosesekerin/swiftdeploy" "Open Repository"
    click P10 "https://github.com/mosesekerin/DevOps-Sandbox" "Open Repository"
```

---

## 🛠 Tech Stack

| Cloud & Infrastructure | Containers & CI/CD | Monitoring & Security | Languages & Tools |
|-------------------------|--------------------|-----------------------|-------------------|
| AWS • Terraform • Ansible • Cloud-Init | Docker • Docker Compose • GitHub Actions | Prometheus • Grafana • Loki • Trivy • OPA • Nginx | Python • Bash • Git • Linux • FastAPI • Redis |

---

# 📂 Engineering Projects

## 🔄 End-to-End DevOps Pipelines

### 🚀 [NotesApp: Infrastructure Evolution Pipeline](https://github.com/mosesekerin/systems-evolution-lab)

A complete journey from manual bash provisioning to a fully automated CI/CD pipeline. This project demonstrates how to evolve an infrastructure system through five distinct stages, solving real problems at each step.

**Evolution:** Bash → Terraform → Ansible → Docker → GitHub Actions CI/CD

## Architecture At a Glance

<p align="center">
  <img src="asset/Gemini_Generated_Image_179ffz179ffz179f.jpg" alt="GitHub Banner" width="100%">
</p>

### Highlights

- 📊 5-stage infrastructure evolution documented
- 🔄 100% automated deployment pipeline (~90 seconds)
- 📝 Complete engineering documentation (5,000+ lines)
- 🛠️ Terraform Infrastructure as Code
- ⚙️ Ansible idempotent configuration management
- 🐳 Docker containerization with layer caching
- 🔐 GitHub Actions CI/CD automation
- 🔍 8+ production issues debugged & documented

**Tech:** Terraform • Ansible • Docker • GitHub Actions • AWS • Bash • Systemd

---

## 🔒 Security & Reliability

### 🛡️ [Real-Time Anomaly Detection Engine](https://github.com/mosesekerin/Real-time-anomaly-detection-engine)

Python-based security platform that detects and automatically blocks malicious traffic by analyzing Nginx logs in real-time using statistical anomaly detection and kernel-level network controls.

**Approach:** Statistical signals (Z-score, rate anomalies, error surges) → Automated blocking (iptables) → Intelligent escalation → Real-time alerting

## Architecture At a Glance

<p align="center">
  <img src="asset/Anomaly_Detection_Engine.png" alt="GitHub Banner" width="100%">
</p>

### Highlights

- 📊 4-signal statistical anomaly detection
- ⚡ <1ms detection latency, <50ms automated response
- 🔒 Kernel-level IP blocking via iptables
- 🚨 Intelligent 4-level violation escalation
- 📲 Real-time Slack webhook alerts
- 🎯 200+ automated tests (100% passing)
- 📈 Live dashboard with real-time metrics
- 🧵 5-threaded concurrent daemon architecture

**Tech:** Python • Threading • iptables • Flask • Slack • JSON • systemd

---

### ⚡ [SwiftDeploy CLI](https://github.com/mosesekerin/swiftdeploy)

A deployment automation platform implementing canary deployments, policy-as-code, Prometheus instrumentation, and deployment auditing to improve release confidence and operational visibility.

---

## ⚙️ Platform Engineering

### 🧪 [DevOps Sandbox Platform](https://github.com/mosesekerin/DevOps-Sandbox)

A platform engineering lab for experimenting with ephemeral environments, Docker orchestration, automation, and chaos engineering practices.

---

## 🤖 Automation

### 🤖 [Daily Spiritual Stewardship Tracker](https://github.com/mosesekerin/daily-stewardship-bot)

Production-ready Telegram bot featuring scheduling, persistent storage, Docker deployment, and a scalable multi-user architecture.

---

## 🌍 Product Development

### 🏥 [CuraMap — Best Project, Karatu Cohort 2024](https://codes-tau.vercel.app/)

Co-led the development of a web platform that aggregates registered online pharmacies, helping patients search for medication availability and order from verified providers.

🏆 **Awarded Best Project — Karatu Cohort 2024**

---

# 🏅 Certifications

- 🏅 AWS Certified Solutions Architect – Associate
- ☁️ AWS Certified Cloud Practitioner
- 🎓 Diploma in Cloud Engineering — AltSchool Africa
- 🚀 HNG DevOps Internship
- 🤖 ALX AI Career Essentials

---

## 🌱 Currently Building

- Site Reliability Engineering
- DevSecOps
- Cloud Security

---

# 💡 Engineering Philosophy

The systems I build are guided by a few core principles.

- Design systems for reliability before scale.
- Automate repetitive work wherever possible.
- Prefer Infrastructure as Code over manual configuration.
- Build observable systems that are easy to troubleshoot.
- Treat failures as opportunities to improve the platform.
- Document engineering decisions—not just implementations.

---

## 🌐 Let's Connect

💼 [**LinkedIn**](https://linkedin.com/in/oluwatimileyin-ekerin-7836b7203)

✍ [**Medium**](https://medium.com/@mosesekerin)

📧 [**Email**](mosesekerin@gmail)

📄 [**Resume**](https://drive.google.com/file/d/1LxP04rilqvNoGBnerxX2fdYvv1dzM7HW/view?usp=sharing)

---

# 📈 Open Source Activity

<p align="center">

<img src="https://github-readme-streak-stats.herokuapp.com/?user=mosesekerin&hide_border=true&theme=transparent"/>

</p>

---

> *"Build systems that future engineers will thank you for."*
