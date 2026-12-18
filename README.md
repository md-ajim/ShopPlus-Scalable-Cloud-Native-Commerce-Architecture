# 🛒 ShopPlus – Scalable Cloud-Native E-Commerce Platform

ShopPlus is a **production-ready, scalable, cloud-native e-commerce platform** built with modern full-stack and DevOps best practices. It demonstrates how to design, containerise, and deploy a **secure, high-performance, enterprise-grade system** on cloud infrastructure.

> 🔒 **Proprietary Software — Source Code Not Publicly Available**
> This is a privately owned commercial product. Its production source code and proprietary implementation are maintained in private repositories and are not available for public distribution. Public documentation, architecture diagrams, and technical project details are provided for professional review. Implementation walkthroughs are available upon request through supervised screen-sharing.

---

## 🌐 Live Overview

* 🚀 **Architecture:** Cloud-native, containerised, scalable
* 🔐 **Authentication:** JWT + Google OAuth 2.0
* ☁️ **Deployment:** AWS EC2 (Dockerised)
* ⚡ **Performance:** CDN + caching + optimised queries

---

## 🏗️ Architecture Diagram

```mermaid
flowchart TB
    Users["Users / Clients - shoplentic.store (Web & Mobile)"]

    subgraph AWS["AWS Cloud - us-east-1 (N. Virginia)"]
        subgraph EC2["Amazon EC2 - shopplus-server (t3.micro, us-east-1a, Ubuntu)"]
            SG["Security Group sg-0b2e8c1eeba9885c4 (TCP 80, 443, 22 /32, 5432 /32)"]

            subgraph Docker["Docker Compose - Bridge Network: shopplus-network"]
                Nginx["shopplus-nginx (nginx:stable-alpine, Port 80:80, Max 50MB, HTTP only)"]
                Frontend["shopplus-frontend (Next.js 15.3, React 19, TS, Tailwind v4, NextAuth v4, Port 3000)"]
                Backend["shopplus-backend (Django 5.1.4, DRF, Gunicorn, SimpleJWT, Unfold, Port 8000)"]
                Volumes[("Shared Volumes: static_volume & media_volume (No Redis, mysql:8 off)")]
            end

            Runner["GitHub Actions Self-Hosted Runner (runs-on: self-hosted)"]
        end

        subgraph Managed["AWS Managed Services"]
            CF["Amazon CloudFront CDN (d2jlzos2a8il9t.cloudfront.net, Cache 1y)"]
            S3["Amazon S3 (shopplus-zappa-bucket: static/ & media/)"]
            RDS[("Amazon RDS PostgreSQL (database-1, db.t4g.micro, :5432)")]
        end

        Legacy["Legacy / Unused (zappa_settings.json, appspec.yml, SSH workflow)"]
    end

    subgraph External["External Services"]
        Stripe["Stripe Payments (@stripe/react-stripe-js, test mode)"]
        Google["Google OAuth 2.0 (NextAuth + social-auth-app-django)"]
        Firebase["Firebase (FCM Push & Analytics, firebase_admin)"]
        SMTP["SMTP Gmail (smtp.gmail.com:587 - console.EmailBackend active)"]
    end

    Users -->|"HTTP :80"| SG
    SG --> Nginx

    Nginx -->|"/ & /api/auth/"| Frontend
    Nginx -->|"/api/ & /admin/"| Backend
    Nginx -->|"/static/* & /media/* (HTTPS proxy)"| CF

    Frontend <-->|"INTERNAL_BACKEND_URL"| Backend

    CF -->|"Origin Fetch"| S3
    Backend -->|"S3Boto3 Upload (boto3)"| S3
    Backend -->|"PostgreSQL :5432"| RDS

    Backend -.-> Volumes
    Nginx -.-> Volumes

    Frontend -->|"Checkout / Pay"| Stripe
    Frontend -->|"OAuth Sign-In"| Google
    Backend -->|"Token Verify"| Google
    Backend -->|"FCM"| Firebase
    Frontend -.->|"Web Push SW"| Firebase
    Backend -.->|"OTP (console active)"| SMTP

    Runner -.->|"docker compose deploy"| Docker

    classDef client fill:#EFF6FF,stroke:#2563EB,stroke-width:1.5px,color:#1E3A8A
    classDef proxy fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef app fill:#F8FAFC,stroke:#0F172A,stroke-width:1.5px,color:#0F172A
    classDef backend fill:#ECFDF5,stroke:#092E20,stroke-width:1.5px,color:#092E20
    classDef awsdata fill:#EEF2FF,stroke:#4F46E5,stroke-width:1.5px,color:#312E81
    classDef cdn fill:#F5F3FF,stroke:#7C3AED,stroke-width:1.5px,color:#4C1D95
    classDef s3 fill:#ECFDF5,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef sg fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef ext fill:#FFFFFF,stroke:#64748B,stroke-width:1.4px,color:#0F172A
    classDef warn fill:#FFFBEB,stroke:#F59E0B,stroke-width:1.5px,stroke-dasharray:5 3,color:#92400E
    classDef legacy fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.2px,stroke-dasharray:4 3,color:#475569

    class Users client
    class SG sg
    class Nginx proxy
    class Frontend app
    class Backend backend
    class Volumes ext
    class Runner app
    class CF cdn
    class S3 s3
    class RDS awsdata
    class Legacy legacy
    class Stripe,Google,Firebase ext
    class SMTP warn
```

> Source file: [architecture.mmd](./assets/architecture/architecture.mmd) · Static exports: [PNG](./assets/architecture/architecture.png) | [SVG](./assets/architecture/architecture.svg)

<details>
<summary>View High-Resolution Static Architecture Image</summary>

![Architecture Diagram](./assets/architecture/architecture.png)

</details>

---

## 🧠 Architecture Overview

* **Frontend Layer:** Next.js served via CDN (CloudFront) for fast global delivery
* **Reverse Proxy:** Nginx for SSL termination, routing, and security headers
* **Backend Layer:** Django REST API with JWT + OAuth authentication
* **Cache Layer:** Redis for OTP, sessions, and performance
* **Database:** AWS RDS (MySQL) for managed, reliable storage
* **Storage:** S3 for media/static assets
* **DevOps:** Dockerised services with CI/CD (GitHub Actions) deployed to EC2

---

## 🌟 Key Features

### 🔐 Authentication & Security

* JWT-based authentication
* Google OAuth 2.0 login
* OTP email verification system
* Secure session handling

### 🛍️ E-Commerce Core

* Product & category management
* Order management system
* User & role management

### 💳 Payment Integration

* Integrated Stripe for secure payment processing
* Supports checkout flow with order confirmation
* Uses Stripe test mode for safe transaction simulation
* Backend validates payment and updates order status securely

### ⚡ Performance Optimisation

* Redis caching (OTP & sessions)
* Optimised DB queries
* CDN-based asset delivery

### 🎨 Modern UI/UX

* Responsive design
* Smooth animations (Framer Motion)
* Accessible components (Shadcn UI)

---

## 🛠️ Tech Stack

### Frontend

* Next.js (App Router)
* TypeScript
* Tailwind CSS
* Shadcn UI
* Framer Motion

### Backend

* Python, Django
* Django REST Framework (DRF)
* Simple JWT
* social-auth (Google OAuth)

### Database & Cache

* MySQL (AWS RDS)

### Cloud & DevOps

* AWS EC2 (Ubuntu)
* AWS S3 (media)
* AWS CloudFront (CDN)
* Docker & Docker Compose
* Nginx (reverse proxy)
* GitHub Actions (CI/CD via SSH)

---

## ⚙️ CI/CD Pipeline (Zero / Minimal Downtime)

```mermaid
flowchart LR
    S1["1. Push to main (GitHub Repo)"] --> S2["2. Checkout Code (actions/checkout@v4, self-hosted)"]
    S2 --> S3["3. Sync .env Files (backend & frontend)"]
    S3 --> S4["4. Build Images (docker compose build)"]
    S4 --> S5["5. Refresh Containers (up -d --remove-orphans)"]
    S5 --> S6["6. DB Migrations (sleep 10 & migrate)"]
    S6 --> S7["7. Collect Static (collectstatic -> S3)"]
    S7 --> S8["8. Prune & Live (docker image prune -f)"]

    classDef step fill:#F8FAFC,stroke:#334155,stroke-width:1.4px,color:#0F172A
    classDef live fill:#ECFDF5,stroke:#059669,stroke-width:1.6px,color:#065F46
    class S1,S2,S3,S4,S5,S6,S7 step
    class S8 live
```

**Strategy:** Build images on server → replace containers with minimal downtime → run migrations → collect static → cleanup.

### 🔄 Workflow Steps

1. Push to `main` branch
2. GitHub Actions workflow triggers
3. Secure SSH connection to EC2
4. Pull latest code (`git fetch` + `reset --hard`)
5. Build Docker images (`docker compose build`)
6. Refresh containers (`docker compose up -d --remove-orphans`)
7. Run migrations (`manage.py migrate`)
8. Collect static files (`collectstatic`)
9. Cleanup unused images (`docker image prune -f`)


![CI/CD Pipeline](./assets/screenshots/cicd.png)

---

## 🐳 Deployment Architecture

* Services run inside Docker containers
* Nginx handles SSL, routing, and security
* Backend, DB, cache are isolated for scalability
* Minimal downtime deployments via container refresh

---

## 📸 Deployment & Infrastructure Proof

### ☁️ AWS EC2 Instance

![EC2](./assets/screenshots/ec2.png)

### 🔐 Security Group (Ports 80/443)

![Security Group](./assets/screenshots/security-group.png)

### 🗄️ AWS RDS Database

![RDS](./assets/screenshots/rds.png)

### 🪣 S3 Storage

![S3](./assets/screenshots/s3.png)

### 🐳 Docker Containers

![Docker](./assets/screenshots/docker.png)

### 🌐 Live Application

![Live](./assets/screenshots/live.png)

### 🔗 API Response (Postman / Browser)

![API](./assets/screenshots/api.png)

---

## 📂 Project Structure (Simplified)

```bash
frontend/        # Next.js app
backend/         # Django API
nginx/           # Nginx config
compose.yml      # Docker services
```

---

## 📈 Project Highlights

* Designed **scalable cloud-native architecture**
* Implemented **secure authentication system**
* Built **containerised production environment**
* Deployed with **CI/CD automation**
* Achieved **minimal downtime deployment**

---
🔒 Source Code Ownership & Access Policy

ShopPlus is part of my privately owned business portfolio. Its production source code and proprietary business logic are maintained in private repositories and are not publicly available.

Public access is provided to architecture documentation, system design, and technical specifications for professional evaluation and review.

Technical Review: Supervised code walkthroughs are available upon request through screen-sharing. Source code is not available for download, copying, or redistribution.

Owner & Engineering Lead: MD AJIM
---
## 👨‍💻 Author

Full-Stack Software Engineer | Django • Next.js • Cloud & DevOps

* 🌐 Portfolio: [mdajim.work](mdajim.work)
* 💻 GitHub: [https://github.com/md-ajim](https://github.com/md-ajim)
* 🔗 LinkedIn: [https://www.linkedin.com/in/md-ajim/](https://www.linkedin.com/in/md-ajim/)
  
---

## 📌 Final Note

This project demonstrates:

* Real-world system design
* DevOps & cloud deployment skills
* Production-level architecture thinking

---

⭐ If you find this project helpful, consider giving it a star!
