# 🛒 ShopPlus – Scalable Cloud-Native E-Commerce Platform

ShopPlus *(live storefront brand: **ShopLentic** at `shoplentic.store`)* is a **production-grade, containerised, cloud-native e-commerce platform** built with **Next.js 15**, **Django 5.1 / DRF**, **PostgreSQL on AWS RDS**, **Amazon S3 + CloudFront CDN**, and **Docker Compose** on **AWS EC2**, automated via a **self-hosted GitHub Actions CI/CD runner**.

> 🔒 **Proprietary Software — Architecture & Documentation Showcase**
> This repository showcases the system architecture, container orchestration, Nginx routing, CI/CD automation, and AWS infrastructure proof for professional evaluation. Production application source code is maintained in private repositories; supervised walkthroughs are available upon request.

---

## 🌐 Live Overview

* 🚀 **Architecture:** Containerised 3-service Docker Compose stack (`nginx`, `frontend`, `backend`) on AWS EC2 (`us-east-1`)
* 🔐 **Authentication & Security:** JWT (`SimpleJWT`) + Google OAuth 2.0 (`NextAuth` & `social-auth`) + OTP (`django-otp`) + AWS Security Group isolation
* ☁️ **Data & Delivery:** Managed **PostgreSQL** on AWS RDS (`db.t4g.micro`) + **Amazon S3** + **Amazon CloudFront** edge CDN
* ⚙️ **CI/CD:** Self-hosted GitHub Actions runner on EC2 with minimal-downtime container refresh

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
| **Reverse Proxy** | `shopplus-nginx` | `nginx:stable-alpine`, HTTP `:80`, `client_max_body_size 50M` (routes `/`, `/api/auth/`, `/api/`, `/admin/`, `/static/`, `/media/`) |
| **Frontend** | `shopplus-frontend` | Next.js `15.3`, React `19`, TypeScript `5`, Tailwind v4, Shadcn/Radix, Framer Motion, NextAuth v4 (`node:20-alpine`) |
| **Backend** | `shopplus-backend` | Django `5.1.4`, DRF `3.17`, Gunicorn, SimpleJWT, Unfold Admin, `django-storages`, `django-otp` (`python:3.13-slim`) |
| **CDN & Storage** | CloudFront + S3 | `d2jlzos2a8il9t.cloudfront.net` (1-year cache) → `shopplus-zappa-bucket` (`static/`, `media/`) |
| **Database** | Amazon RDS | **PostgreSQL** (`database-1`, `db.t4g.micro`, `:5432`) via `psycopg2-binary` (SQLite fallback when `DEBUG=True`) |
| **External Services** | Integrations | Stripe (`@stripe/react-stripe-js`), Google OAuth 2.0, Firebase (FCM & Analytics), Gmail SMTP (`console.EmailBackend` active in dev) |
| **Volumes & Legacy** | Compose / Unused | `static_volume`, `media_volume` · Unused artifacts: `zappa_settings.json`, `appspec.yml`, commented SSH workflow |

> Source: [architecture.mmd](./assets/architecture/architecture.mmd) · Static exports: [PNG](./assets/architecture/architecture.png) | [SVG](./assets/architecture/architecture.svg)

<details>
<summary>View High-Resolution Static Architecture Diagram</summary>

![Architecture Diagram](./assets/architecture/architecture.png)

</details>

---

## 🧠 Architecture Overview

1. **Ingress & Security Group:** Incoming client requests hit AWS Security Group `sg-0b2e8c1eeba9885c4` (HTTP `80` / HTTPS `443` open; SSH `22` & PostgreSQL `5432` restricted to `/32`).
2. **Reverse Proxy (`shopplus-nginx`):** Routes `/` and `/api/auth/` to Next.js (`:3000` with WebSocket upgrade support), `/api/` and `/admin/` to Django/Gunicorn (`:8000`), and proxies `/static/` and `/media/` over HTTPS to CloudFront with 1-year `Cache-Control` headers.
3. **Frontend Container (`shopplus-frontend`):** Multi-stage `node:20-alpine` build serving Next.js 15 App Router, protected routes via `middleware.js`, NextAuth v4 session handling, Stripe Checkout UI, and Firebase Cloud Messaging service worker.
4. **Backend Container (`shopplus-backend`):** `python:3.13-slim` running Gunicorn WSGI (`settings.wsgi`), serving DRF endpoints, Unfold Admin, JWT/OAuth2/OTP auth, and uploading static/media assets to S3 via `django-storages` + `boto3`.
5. **Managed Data & CDN:** Persistent relational data lives in **Amazon RDS (PostgreSQL)**; static and media assets are stored in **Amazon S3** and distributed globally via **Amazon CloudFront**.

---

## 🌟 Key Engineering Features

* **Authentication & Security:** JWT (`SimpleJWT`), Google OAuth 2.0 (`NextAuth` + `social-auth-app-django` / `drf-social-oauth2`), TOTP/HOTP OTP (`django-otp`), route protection (`middleware.js`), CORS/CSRF protection, and `django-simple-history` audit logging.
* **E-Commerce Core:** Product & category catalogue, cart & wishlist state (`Zustand` + `TanStack Query`), order & address management, and `django-unfold` admin dashboard.
* **Payment Integration:** Integrated **Stripe** (`@stripe/react-stripe-js` + `stripe` in test mode) for secure checkout and payment confirmation.
* **Real-Time Notifications & Analytics:** **Firebase Cloud Messaging** (`firebase-messaging-sw.js` + `firebase_admin`) for web push notifications and analytics.
* **Asset Delivery & Performance:** Multi-stage Docker builds, Nginx proxy caching headers, WhiteNoise middleware, and CloudFront CDN backed by Amazon S3.

---

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Frontend** | Next.js `15.3.4` (App Router), React `19.1`, TypeScript `5`, Tailwind CSS `4`, Shadcn UI / Radix UI, Framer Motion, NextAuth v4, TanStack Query, Zustand, React Hook Form, Zod, Axios |
| **Backend** | Python `3.13`, Django `5.1.4`, Django REST Framework `3.17.1`, Gunicorn `25.3`, SimpleJWT, `django-oauth-toolkit`, `social-auth-app-django`, `django-otp`, `django-unfold`, `django-storages`, `boto3` |
| **Database & Storage** | PostgreSQL (Amazon RDS `db.t4g.micro`), Amazon S3 (`shopplus-zappa-bucket`), Amazon CloudFront CDN |
| **External Services** | Stripe, Google OAuth 2.0, Firebase (FCM & Analytics), Gmail SMTP (`smtp.gmail.com:587`) |
| **Cloud & DevOps** | AWS EC2 (`t3.micro`, Ubuntu), Docker & Docker Compose, Nginx (`stable-alpine`), GitHub Actions (Self-Hosted Runner) |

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

**Workflow ([deploy.yml](./.github/workflows/deploy.yml)):** Runs directly on the EC2 **self-hosted GitHub Actions runner** (`concurrency: production-deploy`):

1. Triggered on push to `main` → checks out latest code (`actions/checkout@v4`).
2. Syncs production `.env` files for `backend` and `frontend` on the host.
3. Builds updated Docker images (`docker compose build`) while existing containers keep serving traffic.
4. Refreshes containers (`docker compose up -d --remove-orphans`).
5. Waits 10s and runs Django migrations (`docker compose exec -T backend python manage.py migrate --noinput`).
6. Collects and syncs static files to S3 (`docker compose exec -T backend python manage.py collectstatic --noinput`).
7. Cleans up dangling images (`docker image prune -f`).

![CI/CD Pipeline](./assets/screenshots/cicd.png)

---

## 📸 Deployment & Infrastructure Proof

### ☁️ AWS EC2 Instance (`shopplus-server`, `t3.micro`)
![EC2](./assets/screenshots/ec2.png)

### 🔐 Security Group (`sg-0b2e8c1eeba9885c4`)
![Security Group](./assets/screenshots/security-group.png)

### 🗄️ AWS RDS Database (`PostgreSQL`, `db.t4g.micro`)
![RDS](./assets/screenshots/rds.png)

### 🪣 Amazon S3 (`shopplus-zappa-bucket`)
![S3](./assets/screenshots/s3.png)

### 🐳 Docker Containers (`shopplus-nginx`, `shopplus-frontend`, `shopplus-backend`)
![Docker](./assets/screenshots/docker.png)

### 🌐 Live Application (`shoplentic.store`)
![Live](./assets/screenshots/live.png)

### 🔗 API Response
![API](./assets/screenshots/api.png)

---

## 📂 Project Structure

```text
.
├── .github/workflows/deploy.yml   # Self-hosted GitHub Actions CI/CD pipeline
├── assets/
│   ├── architecture/              # Architecture diagrams (Mermaid, SVG, PNG)
│   └── screenshots/               # AWS, Docker, CI/CD, and Live proofs
├── backend/                       # Django 5.1 + DRF + Gunicorn container
├── frontend/                      # Next.js 15 + TypeScript + Tailwind container
├── nginx/default.conf             # Reverse proxy & CloudFront routing rules
└── docker-compose.yml             # Multi-container orchestration (shopplus-network)
```

---

## 👨‍💻 Author & Engineering Lead

**MD AJIM** — Full-Stack Software Engineer | Django • Next.js • Cloud & DevOps

* 🌐 Portfolio: [https://mdajim.work](https://mdajim.work)
* 💻 GitHub: [https://github.com/md-ajim](https://github.com/md-ajim)
* 🔗 LinkedIn: [https://www.linkedin.com/in/md-ajim/](https://www.linkedin.com/in/md-ajim/)

> Supervised architecture & code walkthroughs are available upon request for hiring teams and technical reviewers.

---

⭐ If you find this architecture helpful, consider giving it a star!
