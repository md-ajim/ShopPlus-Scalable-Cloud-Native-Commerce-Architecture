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
%%{init: {"theme": "base", "flowchart": {"curve": "basis", "nodeSpacing": 48, "rankSpacing": 58, "padding": 16}, "themeVariables": {"fontFamily": "ui-sans-serif, system-ui, -apple-system, sans-serif", "fontSize": "13px", "lineColor": "#111111", "primaryColor": "#FFFFFF", "primaryBorderColor": "#111111", "primaryTextColor": "#000000", "secondaryColor": "#F5F5F5", "tertiaryColor": "#FFFFFF", "edgeLabelBackground": "#FFFFFF"}}}%%
flowchart TB
    Client(["Users &amp; Browsers<br/>shoplentic.store"])

    subgraph AWS["AWS Cloud · us-east-1"]
        subgraph EC2["EC2 · shopplus-server (t3.micro, Ubuntu)"]
            subgraph Docker["Docker Compose · shopplus-network"]
                Nginx["shopplus-nginx<br/>Reverse Proxy · :80"]
                FE["shopplus-frontend<br/>Next.js 15 · :3000"]
                BE["shopplus-backend<br/>Django 5.1 / Gunicorn · :8000"]
            end
        end

        subgraph Data["Managed Delivery &amp; Data"]
            CF["Amazon CloudFront<br/>Edge CDN"]
            S3["Amazon S3<br/>Static &amp; Media"]
            RDS[("Amazon RDS<br/>PostgreSQL · :5432")]
        end
    end

    subgraph Ext["External Services"]
        Stripe["Stripe<br/>Payments"]
        OAuth["Google OAuth 2.0<br/>Social Auth"]
        FCM["Firebase<br/>Push &amp; Analytics"]
        SMTP["Gmail SMTP*<br/>Email / OTP"]
    end

    Client -->|"HTTP :80"| Nginx
    Nginx -->|"/ · /api/auth/"| FE
    Nginx -->|"/api/ · /admin/"| BE
    Nginx -.->|"/static/ · /media/"| CF

    FE <-->|"NextAuth API"| BE
    CF -->|"Origin"| S3
    BE -->|"S3Boto3"| S3
    BE -->|"SQL"| RDS

    FE --> Stripe
    FE --> OAuth
    BE --> OAuth
    BE --> FCM
    BE -.-> SMTP

    classDef client fill:#000000,stroke:#000000,stroke-width:1.5px,color:#FFFFFF
    classDef proxy fill:#E5E5E5,stroke:#000000,stroke-width:1.8px,color:#000000
    classDef service fill:#FFFFFF,stroke:#000000,stroke-width:1.6px,color:#000000
    classDef data fill:#F5F5F5,stroke:#111111,stroke-width:1.5px,color:#000000
    classDef ext fill:#FFFFFF,stroke:#525252,stroke-width:1.3px,color:#111111
    classDef warn fill:#FFFFFF,stroke:#000000,stroke-width:1.4px,stroke-dasharray:4 3,color:#000000

    class Client client
    class Nginx proxy
    class FE,BE service
    class CF,S3,RDS data
    class Stripe,OAuth,FCM ext
    class SMTP warn

    style AWS fill:#FFFFFF,stroke:#000000,stroke-width:1.5px,color:#000000
    style EC2 fill:#FAFAFA,stroke:#404040,stroke-width:1.3px,stroke-dasharray:5 4,color:#000000
    style Docker fill:#FFFFFF,stroke:#525252,stroke-width:1.2px,stroke-dasharray:3 3,color:#000000
    style Data fill:#FAFAFA,stroke:#737373,stroke-width:1.2px,color:#000000
    style Ext fill:#FAFAFA,stroke:#737373,stroke-width:1.2px,color:#000000
```

| Layer | Component | Details |
| :--- | :--- | :--- |
| **Compute & Network** | EC2 `shopplus-server` | `t3.micro`, `us-east-1a`, Ubuntu · SG `sg-0b2e8c1eeba9885c4` (TCP `80`, `443`, `22/32`, `5432/32`) |
| **Reverse Proxy** | `shopplus-nginx` | `nginx:stable-alpine`, HTTP `:80`, `client_max_body_size 50M` (no TLS block in `default.conf`) |
| **Frontend** | `shopplus-frontend` | Next.js `15.3`, React `19`, TypeScript, Tailwind v4, Shadcn/Radix, Framer Motion, NextAuth v4 |
| **Backend** | `shopplus-backend` | Django `5.1.4`, DRF `3.17`, Gunicorn, SimpleJWT, Unfold Admin, `django-storages`, `django-otp` |
| **CDN & Storage** | CloudFront + S3 | `d2jlzos2a8il9t.cloudfront.net` (1y cache) → `shopplus-zappa-bucket` (`static/`, `media/`) |
| **Database** | Amazon RDS | PostgreSQL (`database-1`, `db.t4g.micro`, `:5432`) · No Redis deployed · `mysql:8` commented out |
| **Email (\*)** | Gmail SMTP | `smtp.gmail.com:587` TLS configured; `console.EmailBackend` currently active in `settings.py` |
| **Volumes & Legacy** | Compose / Unused | `static_volume`, `media_volume` · Unused: `zappa_settings.json`, `appspec.yml`, SSH deploy workflow |

> Source: [architecture.mmd](./assets/architecture/architecture.mmd) · Static exports: [PNG](./assets/architecture/architecture.png) | [SVG](./assets/architecture/architecture.svg)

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
%%{init: {"theme": "base", "flowchart": {"curve": "linear", "nodeSpacing": 24, "rankSpacing": 32}, "themeVariables": {"fontFamily": "ui-sans-serif, system-ui, -apple-system, sans-serif", "fontSize": "12px", "lineColor": "#111111", "primaryColor": "#FFFFFF", "primaryBorderColor": "#111111", "primaryTextColor": "#000000"}}}%%
flowchart LR
    S1["1. Push<br/>main branch"] --> S2["2. Checkout<br/>self-hosted runner"]
    S2 --> S3["3. Sync .env<br/>backend &amp; frontend"]
    S3 --> S4["4. Build<br/>docker compose build"]
    S4 --> S5["5. Deploy<br/>up -d --remove-orphans"]
    S5 --> S6["6. Migrate<br/>manage.py migrate"]
    S6 --> S7["7. Static<br/>collectstatic → S3"]
    S7 --> S8(["8. Live<br/>image prune -f"])

    classDef step fill:#FFFFFF,stroke:#000000,stroke-width:1.4px,color:#000000
    classDef done fill:#000000,stroke:#000000,stroke-width:1.6px,color:#FFFFFF
    class S1,S2,S3,S4,S5,S6,S7 step
    class S8 done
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
