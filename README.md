# 🚀 Marginal — 3-Tier Blog App on AWS EKS (Jenkins CI/CD Pipeline)

![AWS EKS](https://img.shields.io/badge/AWS_EKS-FF9900?style=for-the-badge&logoColor=white)
![Amazon ECR](https://img.shields.io/badge/Amazon_ECR-E47911?style=for-the-badge&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy_Security-1904DA?style=for-the-badge&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

A production-style 3-tier blog application (**React/Vite** frontend, **Node.js/Express** backend, and **MySQL 8.0** database) deployed to **Amazon EKS** (`ap-south-1`) through an automated **11-stage Jenkins CI/CD pipeline** with **SonarQube** static code analysis, **Trivy** container vulnerability scanning, and **Amazon ECR** image storage.

---

## 🏗️ Architecture Overview

```text
GitHub (Pushraj/BlogReact)
        │
        ▼
Jenkins CI/CD Server (EC2 - Ubuntu, Port 8080)
  ├── 🛠️ Build & Test (Node.js / Vite)
  ├── 🔍 SonarQube Analysis & Quality Gate (Port 9000)
  ├── 🐳 Multi-Stage Docker Build (Frontend & Backend)
  ├── 🛡️ Trivy Container Vulnerability Scan
  └── 📦 Image Versioning & Push ──▶ Amazon ECR (ap-south-1)
                                          │
                                          ▼
                            ☁️ Amazon EKS Cluster (blogapp-eks)
                            Namespace: blogapp
                            ┌──────────────────────────────────────┐
                            │ 🌐 AWS LoadBalancer (frontend-service)│
                            │                 │                    │
                            │   ⚛️ Frontend Deployment (2 Pods)     │
                            │       Nginx + React/Vite Bundle      │
                            │                 │ /api               │
                            │   🔌 Backend ClusterIP (Port 5000)   │
                            │                 │                    │
                            │   🟢 Backend Deployment (2 Pods)     │
                            │         Node.js / Express API        │
                            │                 │ :3306              │
                            │   🔗 MySQL Headless Service          │
                            │                 │                    │
                            │   🐬 MySQL 8.0 StatefulSet (1 Pod)   │
                            └──────────────────────────────────────┘
```

---

## 📂 Repository Structure

```text
BlogReact/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── db.js                 # MySQL connection pool (allowPublicKeyRetrieval enabled)
│   │   ├── middleware/
│   │   │   └── auth.js               # JWT authentication middleware
│   │   ├── routes/
│   │   │   ├── auth.js               # Auth endpoints
│   │   │   └── posts.js              # Blog post CRUD endpoints
│   │   └── server.js                 # Express server entrypoint (Port 5000)
│   ├── .dockerignore
│   ├── .env.example
│   ├── Dockerfile                    # Multi-stage backend container image
│   └── package.json
├── database/
│   └── init.sql                      # Schema and seed blog posts
├── frontend/
│   ├── src/                          # React application source
│   ├── .dockerignore
│   ├── .env.example
│   ├── default.conf.template         # Nginx reverse proxy config (/api -> backend-service:5000)
│   ├── Dockerfile                    # Multi-stage Vite build + Nginx image
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── k8s/
│   ├── 00-namespace-config.yaml      # blogapp namespace & app-config ConfigMap
│   ├── 01-secrets.yaml.example       # Secrets template (DB credentials & JWT secret)
│   ├── 02-mysql-statefulset.yaml     # MySQL 8.0 StatefulSet & headless Service
│   ├── 03-backend.yaml               # Backend Deployment (2 replicas) & ClusterIP Service
│   └── 04-frontend.yaml              # Frontend Deployment (2 replicas) & LoadBalancer Service
├── Jenkinsfile                       # 11-stage declarative CI/CD pipeline
└── README.md
```

---

## ⚙️ 11-Stage Jenkins CI/CD Pipeline

The declarative `Jenkinsfile` automates the complete build-to-deploy lifecycle:

| Stage | Name | Description |
| :---: | :--- | :--- |
| **1** | 📥 **Checkout** | Pulls the latest source code from the `main` branch. |
| **2** | 🔨 **Build** | Installs backend dependencies (`npm install`) and builds the React/Vite frontend bundle (`npm ci && npm run build`). |
| **3** | 🧪 **Test** | Runs automated application verification checks. |
| **4** | 🔍 **SonarQube Analysis** | Scans `frontend/src` and `backend/src` using `sonar-scanner`. |
| **5** | ✅ **Quality Gate** | Waits for the SonarQube webhook callback to enforce code quality gates (A ratings across Reliability, Security, and Maintainability). |
| **6** | 🐳 **Docker Build** | Builds multi-stage `blogapp-backend` and `blogapp-frontend` container images. |
| **7** | 🛡️ **Trivy Scan** | Scans built container images for vulnerabilities prior to registry push. |
| **8** | 🏷️ **Image Versioning** | Tags images with the Jenkins `${BUILD_NUMBER}` for release traceability. |
| **9** | ☁️ **Push to ECR** | Authenticates with Amazon ECR (`ap-south-1`) and pushes versioned images. |
| **10** | 🚀 **EKS Deployment** | Updates `kubeconfig` for `blogapp-eks`, injects the versioned image tags into `k8s/03-backend.yaml` and `k8s/04-frontend.yaml`, and applies all manifests. |
| **11** | 🩺 **Deployment Validation** | Runs `kubectl rollout status` across `statefulset/mysql`, `deployment/backend`, and `deployment/frontend` to verify healthy, ready pods. |

---

## ☁️ AWS & Kubernetes Setup Summary

| Component | Configuration |
| :--- | :--- |
| 🌍 **AWS Region** | `ap-south-1` (Asia Pacific - Mumbai) |
| ☸️ **EKS Cluster** | `blogapp-eks` (Managed Node Group: `standard-workers`, 2 Ready Nodes) |
| 🧩 **EKS Add-ons** | `vpc-cni`, `kube-proxy`, `coredns`, `metrics-server` |
| 📦 **ECR Repositories** | `blogapp-backend`, `blogapp-frontend` (AES-256 encrypted) |
| 🖥️ **CI/CD Server** | EC2 (`devops-cicd-server`) running Jenkins, Docker, SonarScanner, Trivy, `kubectl`, AWS CLI |
| 📁 **Kubernetes Namespace** | `blogapp` |
| 🟢 **Running Workloads** | `frontend` (2/2 Running), `backend` (2/2 Running), `mysql-0` (1/1 Running) |
| 🌐 **Ingress / Exposure** | AWS Classic LoadBalancer on `service/frontend-service` (Port `80`) |

---

## 🚀 Deployment & Verification

### 1. Create Kubernetes Secrets & Init SQL ConfigMap
Apply secrets out-of-band (never commit real credentials to Git):

```bash
kubectl apply -f k8s/00-namespace-config.yaml
kubectl create configmap mysql-init-sql --from-file=database/init.sql -n blogapp
# Create app-secrets from k8s/01-secrets.yaml.example with real values
kubectl apply -f k8s/01-secrets.yaml
```

### 2. Trigger the Jenkins Pipeline
Run **Build Now** on `BlogApp-EKS-Pipeline` in Jenkins to execute all 11 stages automatically.

### 3. Verify Running Pods & LoadBalancer Endpoint

```bash
kubectl get pods,svc -n blogapp
```

### 4. End-to-End Browser Test
Open the `EXTERNAL-IP` DNS of `service/frontend-service` over HTTP in a web browser:

```text
http://<frontend-service-elb-dns>[.ap-south-1.elb.amazonaws.com/](https://.ap-south-1.elb.amazonaws.com/)
```

Confirm the **Marginal** landing page loads cleanly with all seeded blog posts fetched from MySQL via the Node.js API.

---

## 🛠️ Key Troubleshooting Highlights

- 🔐 **MySQL 8 Authentication (`caching_sha2_password`):** Added `allowPublicKeyRetrieval: true` to the `mysql2/promise` pool in `backend/src/config/db.js` to resolve `500` API errors on non-TLS intra-cluster connections between backend pods and `mysql-0`.
- 🩺 **Kubernetes Probes & Rollout Stability:** Configured TCP socket readiness/liveness probes on port `5000` for `backend` and `mysqladmin ping` probes for `mysql-0` with zero-downtime `RollingUpdate` (`maxUnavailable: 0`, `maxSurge: 1`).
- 🔔 **SonarQube Webhook Integration:** Configured the SonarQube-to-Jenkins webhook callback so Stage 5 (`Quality Gate`) receives instant analysis status without timing out.

---

## 🧹 Cleanup

Delete the Kubernetes namespace (which automatically removes the provisioned AWS LoadBalancer) and tear down the cluster when done:

```bash
kubectl delete namespace blogapp
eksctl delete cluster --name blogapp-eks --region ap-south-1
```

---

## 👤 Author

- **Name:** Pushparaj S
- **Platform:** GUVI / HCL Cloud Computing & DevOps
