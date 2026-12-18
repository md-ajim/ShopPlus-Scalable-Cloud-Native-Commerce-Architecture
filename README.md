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
    Users(["Users / Clients<br/>shoplentic.store<br/>Web &amp; Mobile Browsers"])

    subgraph AWS["AWS Cloud · us-east-1 (N. Virginia)"]
        subgraph EC2["Amazon EC2 · shopplus-server (t3.micro, us-east-1a, Ubuntu)"]
            SG["Security Group<br/>sg-0b2e8c1eeba9885c4<br/>TCP 80, 443, 22 /32, 5432 /32"]

            subgraph Docker["Docker Compose · Bridge Network: shopplus-network"]
                Nginx["shopplus-nginx<br/>nginx:stable-alpine · Port 80:80<br/>Max 50MB · HTTP only"]
                Frontend["shopplus-frontend<br/>Next.js 15.3 · React 19 · TS · Tailwind v4<br/>Shadcn/Radix · Framer Motion · NextAuth v4<br/>Expose :3000"]
                Backend["shopplus-backend<br/>Django 5.1.4 · DRF 3.17 · Gunicorn<br/>SimpleJWT · Unfold Admin · django-storages<br/>django-otp · nextCart &amp; authUser · :8000"]
                Volumes[("Shared Volumes<br/>static_volume &amp; media_volume<br/>No Redis · mysql:8 off")]
            end

            Runner["GitHub Actions<br/>Self-Hosted Runner<br/>runs-on: self-hosted"]
        end

        subgraph Managed["AWS Managed Services"]
            CF["Amazon CloudFront CDN<br/>d2jlzos2a8il9t.cloudfront.net<br/>Cache-Control: 1y"]
            S3["Amazon S3<br/>shopplus-zappa-bucket<br/>static/ &amp; media/"]
            RDS[("Amazon RDS PostgreSQL<br/>database-1 · db.t4g.micro<br/>us-east-1a · :5432")]
        end

        Legacy["Legacy / Unused<br/>zappa_settings.json · appspec.yml<br/>Commented SSH workflow"]
    end

    subgraph External["External Services"]
        Stripe["Stripe Payments<br/>@stripe/react-stripe-js<br/>test mode"]
        Google["Google OAuth 2.0<br/>NextAuth GoogleProvider<br/>social-auth-app-django"]
        Firebase["Firebase<br/>FCM Push &amp; Analytics<br/>firebase-messaging-sw.js · firebase_admin"]
        SMTP["SMTP (Gmail)<br/>smtp.gmail.com:587 TLS<br/>console.EmailBackend active"]
    end

    Users -->|"HTTP :80"| SG
    SG --> Nginx

    Nginx -->|"/ &amp; /api/auth/"| Frontend
    Nginx -->|"/api/ &amp; /admin/"| Backend
    Nginx -->|"/static/* &amp; /media/*<br/>(HTTPS proxy)"| CF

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
flowchart LR
    S1["1. Push to main<br/>GitHub Repo<br/>concurrency: production-deploy"] --> S2["2. Checkout Code<br/>actions/checkout@v4<br/>runs-on: self-hosted"]
    S2 --> S3["3. Sync .env Files<br/>/home/ubuntu/shopplus/<br/>backend &amp; frontend"]
    S3 --> S4["4. Build Images<br/>docker compose build<br/>site stays online"]
    S4 --> S5["5. Refresh Containers<br/>docker compose up -d<br/>--remove-orphans"]
    S5 --> S6["6. DB Migrations<br/>sleep 10 &amp; migrate<br/>--noinput (RDS PG)"]
    S6 --> S7["7. Collect Static<br/>collectstatic --noinput<br/>uploads to S3"]
    S7 --> S8(["8. Prune &amp; Live<br/>docker image prune -f<br/>minimal downtime"])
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
