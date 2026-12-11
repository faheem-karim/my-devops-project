# DevOps & Cloud Containerization Assignment Report

**Student Name:** Faheem Karim  
**Project Title:** Containerized 3-Tier Student–Teacher Management Portal on AWS EKS  
**Date:** December 11, 2026  
**GitHub Repository:** https://github.com/faheem-karim/my-devops-project  

---

## Deliverables Summary

| Evaluation Requirement | Status | Location / Reference |
| --- | --- | --- |
| **GitHub Repository Link** | Provided | https://github.com/faheem-karim/my-devops-project |
| **Dockerfiles & Compose** | Provided | `EKS-MERN-Project/DevOps/docker/` & `EKS-MERN-Project/docker-compose.yml` |
| **Kubernetes YAML Manifests** | Provided | `EKS-MERN-Project/DevOps/Kubernetes-Manifests/` |
| **Terraform AWS Infrastructure** | Provided | `EKS-MERN-Project/terraform/` |
| **Deployment Scripts & Guide** | Provided | `EKS-MERN-Project/DevOps/deploy-eks.ps1`, `deploy-eks.sh`, `EKS-MERN-Project/README.md` |
| **Static Code & Packaging Checks** | Verified | `node -c backend/server.js` passed; `package.json` validated; pushed to `main` |

---

## 1. What specific application did you containerize?

I containerized a full-stack, 3-tier **Student–Teacher Management Portal** (`EKS-MERN-Project/`) that allows users to create, view, and delete student and teacher records through a web interface persisted in a relational database.

### Application Tiers
1. **Frontend Tier (`EKS-MERN-Project/student-teacher-app/`)**
   - **Technology:** React 18 SPA (`react-router-dom`) built into static assets and served by **Nginx 1.27** on port `3000`.
   - **Pages & Features:**
     - Home portal (`src/Home.js`) linking to Student and Teacher views.
     - Student Management (`src/Student.js`): Form to add student `name`, `rollNo`, and `class`, table display, and delete action.
     - Teacher Management (`src/Teacher.js`): Form to add teacher `name`, `subject`, and `class`, table display, and delete action.
     - Runtime API configuration (`src/config.js` + `public/env-config.js`) so the backend URL can be injected at container startup.

2. **Backend Tier (`EKS-MERN-Project/backend/server.js`)**
   - **Technology:** Node.js 20 + Express 4 REST API listening on port `3500` using `mysql2` connection pooling.
   - **Endpoints:**
     - `GET /backend` — Basic API connectivity response
     - `GET /backend/health` — Database-backed healthcheck (`SELECT 1`) returning HTTP `200` or `503`
     - `GET /backend/student`, `POST /backend/addstudent`, `DELETE /backend/student/:id`
     - `GET /backend/teacher`, `POST /backend/addteacher`, `DELETE /backend/teacher/:id`
   - Automatically initializes the `student` and `teacher` tables inside the `school` database on startup.

3. **Database Tier (`MySQL 8.0`)**
   - **Technology:** MySQL 8.0 running on port `3306` storing persistent `student` and `teacher` tables in the `school` schema.

### System Architecture

```mermaid
flowchart LR
    User["User Browser"] -->|"HTTP :80"| ALB["AWS Application Load Balancer (Ingress)"]
    ALB -->|"Path: /"| FE_SVC["Frontend Service (:3000)"]
    ALB -->|"Path: /backend"| BE_SVC["Backend Service (:80 -> 3500)"]
    FE_SVC --> FE_POD["React + Nginx Pods (x2)"]
    BE_SVC --> BE_POD["Node.js / Express Pods (x2)"]
    BE_POD -->|"TCP :3306"| DB_SVC["Database Service (:3306)"]
    DB_SVC --> DB_POD["MySQL 8.0 Pod"]
    DB_POD --> PVC["EBS gp3 PVC (5Gi)"]
```

---

## 2. Do you have a GitHub repository for the project?

Yes. The complete project source code, container definitions, Terraform infrastructure code, and Kubernetes manifests are hosted on GitHub:

- **Repository URL:** https://github.com/faheem-karim/my-devops-project
- **Branch:** `main`

### Repository Layout
```text
my-devops-project/
├── .gitignore
├── README.md
├── ASSIGNMENT_REPORT.md
└── EKS-MERN-Project/
    ├── .env.example
    ├── docker-compose.yml
    ├── iam-policy.json
    ├── README.md
    ├── backend/
    │   ├── .dockerignore
    │   ├── package.json
    │   └── server.js
    ├── student-teacher-app/
    │   ├── .dockerignore
    │   ├── docker-entrypoint.sh
    │   ├── package.json
    │   ├── public/
    │   └── src/
    ├── DevOps/
    │   ├── deploy-eks.ps1
    │   ├── deploy-eks.sh
    │   ├── docker/
    │   │   ├── Dockerfile-Backend
    │   │   ├── Dockerfile-Database
    │   │   └── Dockerfile-Frontend
    │   └── Kubernetes-Manifests/
    │       ├── ingress.yaml
    │       ├── Backend/ (deployment.yaml, service.yaml)
    │       ├── Database/ (namespace.yaml, storageclass.yaml, pvc.yaml, secrets.yaml, deployment.yaml, service.yaml)
    │       └── Frontend/ (deployment.yaml, service.yaml)
    └── terraform/
        ├── versions.tf
        ├── variables.tf
        ├── terraform.tfvars.example
        ├── vpc.tf
        ├── ecr.tf
        ├── eks.tf
        ├── alb-controller.tf
        └── outputs.tf
```

---

## 3. Do you have Dockerfiles (and Docker Compose)?

Yes. Each tier has its own dedicated Dockerfile under `EKS-MERN-Project/DevOps/docker/`, and all three containers are orchestrated locally using `EKS-MERN-Project/docker-compose.yml`.

### Dockerfiles
1. **Frontend (`EKS-MERN-Project/DevOps/docker/Dockerfile-Frontend`)**
   - **Multi-stage build:**
     - **Stage 1 (`node:20-alpine`):** Installs npm packages and runs `npm run build` to produce an optimized React static bundle.
     - **Stage 2 (`nginx:1.27-alpine`):** Copies the compiled `/app/build` output to `/usr/share/nginx/html`, normalizes line endings and executes `docker-entrypoint.sh` to inject `window.__ENV__.REACT_APP_API_BASE_URL` at runtime, and serves the SPA on port `3000` (with optional Nginx `/backend` reverse-proxying for Docker Compose).
2. **Backend (`EKS-MERN-Project/DevOps/docker/Dockerfile-Backend`)**
   - Uses `node:20-alpine`, installs production dependencies (`npm ci --omit=dev || npm install --omit=dev`), exposes port `3500`, and runs `node server.js`.
3. **Database (`EKS-MERN-Project/DevOps/docker/Dockerfile-Database`)**
   - Uses `mysql:8.0`, exposes port `3306`, declares `VOLUME /var/lib/mysql`, and runs `mysqld`.

### Local Orchestration (`EKS-MERN-Project/docker-compose.yml`)
- **`database`**: Built from `Dockerfile-Database`, mounts named volume `mysql_data:/var/lib/mysql`, runs a `mysqladmin ping` healthcheck.
- **`backend`**: Built from `Dockerfile-Backend`, waits for `database` (`condition: service_healthy`), exposes `3500:3500`, runs a `/backend/health` healthcheck.
- **`frontend`**: Built from `Dockerfile-Frontend`, waits for `backend` (`condition: service_healthy`), exposes `3000:3000`, sets `BACKEND_UPSTREAM=http://backend:3500` so browser API calls to `/backend` proxy seamlessly to the backend container.

---

## 4. Do you have Kubernetes YAML configuration files?

Yes. All Kubernetes manifests live in `EKS-MERN-Project/DevOps/Kubernetes-Manifests/` and deploy the application into a dedicated `mern` namespace.

| Tier / Component | File | Purpose |
| --- | --- | --- |
| **Namespace** | `Database/namespace.yaml` | Creates the `mern` namespace |
| **StorageClass** | `Database/storageclass.yaml` | Defines encrypted `gp3` storage via `ebs.csi.aws.com` (`WaitForFirstConsumer`) |
| **PVC** | `Database/pvc.yaml` | Requests a `5Gi` `ReadWriteOnce` EBS volume (`db-pvc`) |
| **Secret** | `Database/secrets.yaml` | Stores base64-encoded DB credentials (`host`, `user`, `password`, `database`) |
| **Database Deployment** | `Database/deployment.yaml` | Runs `mysql:8.0` with `Recreate` strategy, `mysqladmin ping` probes, resource limits, and EBS volume mount |
| **Database Service** | `Database/service.yaml` | Internal `ClusterIP` service exposing MySQL on port `3306` (`database:3306`) |
| **Backend Deployment** | `Backend/deployment.yaml` | Runs `2` replicas on port `3500` with `/backend/health` readiness/liveness probes and `db-credentials` env vars |
| **Backend Service** | `Backend/service.yaml` | Internal `ClusterIP` service mapping port `80` → `targetPort: 3500` |
| **Frontend Deployment** | `Frontend/deployment.yaml` | Runs `2` Nginx/React replicas on port `3000` with `/` probes and `REACT_APP_API_BASE_URL="/backend"` |
| **Frontend Service** | `Frontend/service.yaml` | Internal `ClusterIP` service exposing port `3000` |
| **ALB Ingress** | `ingress.yaml` | `ingressClassName: alb`, internet-facing IP target mode, routes `/backend` → `backend:80` and `/` → `frontend:3000` |

---

## 5. Which AWS services did you use?

All AWS cloud infrastructure is codified using **Terraform** in `EKS-MERN-Project/terraform/`:

| AWS Service | Terraform File | Role in Architecture |
| --- | --- | --- |
| **Amazon VPC** (Subnets, IGW, NAT Gateway, Route Tables) | `terraform/vpc.tf` | Creates isolated `10.0.0.0/16` network with 2 public subnets (for the internet-facing ALB) and 2 private subnets (for EKS worker nodes), tagged with `kubernetes.io/role/elb` and `kubernetes.io/role/internal-elb`. |
| **Amazon EKS** | `terraform/eks.tf` | Provisions the managed Kubernetes control plane (`v1.31`), OIDC provider for IRSA, and EKS addons (`vpc-cni`, `coredns`, `kube-proxy`, `aws-ebs-csi-driver`). |
| **Amazon EC2** | `terraform/eks.tf` | Runs the EKS Managed Node Group (`t3.medium`, scaling 1–4 nodes, desired 2) inside private subnets. |
| **Amazon ECR** | `terraform/ecr.tf` | Hosts private Docker image repositories (`eks-mern-backend` and `eks-mern-frontend`) with image scanning on push and a lifecycle policy retaining the last 10 images. |
| **Amazon EBS** (via EBS CSI Driver) | `terraform/eks.tf` + `Database/storageclass.yaml` | Dynamically provisions encrypted `gp3` block storage volumes (`5Gi`) for MySQL persistence across pod restarts. |
| **AWS Application Load Balancer (ALB)** | `terraform/alb-controller.tf` + `ingress.yaml` | Deployed via the `aws-load-balancer-controller` Helm chart (`v1.8.1`), provisioning an internet-facing ALB for path-based routing (`/` and `/backend`). |
| **AWS IAM & OIDC (IRSA)** | `terraform/eks.tf`, `terraform/alb-controller.tf`, `iam-policy.json` | Grants least-privilege IAM roles to the EKS control plane, EC2 worker nodes, EBS CSI driver service account, and AWS Load Balancer Controller service account. |
| **Amazon CloudWatch** | `terraform/eks.tf` | Captures EKS cluster control-plane and node telemetry. |

---

## 6. Did you successfully deploy the application?

### Implementation & Verification Scope
- **Completed & Verified:**
  - Full application source code, multi-stage Dockerfiles, `docker-compose.yml`, Terraform IaC (`terraform/`), Kubernetes YAML manifests (`DevOps/Kubernetes-Manifests/`), and automated EKS deployment scripts (`DevOps/deploy-eks.ps1` and `DevOps/deploy-eks.sh`) are complete and published in the GitHub repository (`main` branch).
  - Verified backend JavaScript syntax (`node -c EKS-MERN-Project/backend/server.js`, exit code `0`) and JSON validity of `backend/package.json` and `student-teacher-app/package.json`.
- **Environment Limitation (Live Runtime):**
  - Live local container execution (`docker compose up`) and live AWS EKS provisioning (`terraform apply` / `kubectl apply`) were **not** executed on this local workstation because the host machine does not support hardware virtualization / Docker Desktop, and `docker`, `terraform`, `kubectl`, and `aws` CLI are not installed locally.

### Reproducible Deployment Workflow
On any virtualization-enabled host or AWS CloudShell environment with `docker`, `terraform`, `kubectl`, and `aws` CLI configured, the entire stack deploys with:

```powershell
# 1. Local Docker Compose
cd EKS-MERN-Project
docker compose up --build -d

# 2. Provision AWS Infrastructure (VPC, EKS, ECR, EBS CSI, ALB Controller)
cd terraform
copy terraform.tfvars.example terraform.tfvars
terraform init
terraform apply

# 3. Build, Push Images to ECR & Deploy to EKS
cd ..
.\DevOps\deploy-eks.ps1
kubectl get all,pvc,ingress -n mern
```

---

## 7. Do you have screenshots demonstrating the working application?

No live runtime screenshots are attached in this report because the local development machine lacks hardware virtualization support for Docker/WSL2 and does not have `terraform`, `kubectl`, or AWS CLI installed to provision an active EKS cluster.

All deployment artifacts—including the Dockerfiles, `docker-compose.yml`, Terraform modules, Kubernetes manifests, and automated deployment scripts (`deploy-eks.ps1` / `deploy-eks.sh`)—are available in the GitHub repository (https://github.com/faheem-karim/my-devops-project) for full inspection and reproducible execution.

---

## 8. What technical challenges did you encounter and how did you solve them?

1. **Backend Crash-Looping Before MySQL Initialization**
   - **Challenge:** The original `backend/server.js` used a single `mysql.createConnection()` call at startup and immediately exited (`process.exit(1)`) if MySQL was still initializing. In both Docker Compose and Kubernetes, the database takes several seconds on first boot to become ready.
   - **Solution:** Replaced the single connection with `mysql.createPool()` and implemented `initDatabaseWithRetry()` (retrying up to 30 times at 3-second intervals), added a `/backend/health` endpoint (`SELECT 1`), and configured `depends_on: condition: service_healthy` in `docker-compose.yml` alongside Kubernetes `readinessProbe` and `livenessProbe` checks.

2. **Build-Time vs. Runtime API URL & CORS Conflicts Across Environments**
   - **Challenge:** Create React App bakes `REACT_APP_API_BASE_URL` at build time, and the original `Frontend/deployment.yaml` pointed to an `http://<your-domain-name>/backend` placeholder while running the React development server (`npm start`) inside the container.
   - **Solution:** Switched `Dockerfile-Frontend` to a production multi-stage build (`node:20-alpine` → `nginx:1.27-alpine`), added runtime configuration injection (`public/env-config.js` + `src/config.js` + `docker-entrypoint.sh`) defaulting to `/backend`, configured Nginx to proxy `/backend` to `http://backend:3500` in Docker Compose, and configured AWS ALB Ingress to route `/backend` and `/` under the same origin on EKS (eliminating CORS issues).

3. **Infinite API Fetch Loop in the React `Teacher` Component**
   - **Challenge:** In `student-teacher-app/src/Teacher.js`, `useEffect(..., [getData])` depended on an un-memoized `getData` function recreated on every render, causing continuous `/backend/teacher` API calls in a loop.
   - **Solution:** Wrapped `getData` in `useCallback(..., [])` and cloned the form payload before resetting state in `handleSubmit`.

4. **Non-Portable Kubernetes `hostPath` Storage & Broken ALB Ingress Annotations**
   - **Challenge:** The original database manifests used a local `hostPath` `PersistentVolume` (`pv.yaml`) with `storageClassName: standard`, which fails across multi-node AWS EKS clusters. Additionally, `ingress.yaml` included an NGINX-specific annotation (`alb.ingress.kubernetes.io/rewrite-target: /$2`) that does not apply to AWS ALB and a hardcoded `host: <your-domain-name>` placeholder.
   - **Solution:** Provisioned the `aws-ebs-csi-driver` EKS addon via Terraform IRSA, added an encrypted `gp3` `StorageClass` (`storageclass.yaml`) for dynamic EBS volume provisioning in `pvc.yaml`, removed the incompatible `rewrite-target` annotation, and removed the hardcoded `host` rule so the ALB DNS name works immediately.

5. **Outdated Base Images, MySQL SSL Mismatch, and Windows CRLF Line Endings**
   - **Challenge:** `Dockerfile-Backend` used end-of-life `node:14`, `Dockerfile-Database` used unpinned `mysql:latest`, `server.js` forced SSL even for local/in-cluster MySQL, and shell entrypoint scripts edited on Windows risk `\r\n` execution errors inside Alpine Linux containers.
   - **Solution:** Standardized on `node:20-alpine`, `nginx:1.27-alpine`, and `mysql:8.0`; made SSL opt-in via `DB_SSL=true` in `server.js`; and added `sed -i 's/\r$//'` in `Dockerfile-Frontend` when installing `docker-entrypoint.sh`.
