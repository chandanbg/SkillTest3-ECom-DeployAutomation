# E-Commerce Store Microservices Deployment using Docker & Terraform on AWS - Skill Test 3

## Project Overview

This project demonstrates the deployment of a **Microservices-based E-Commerce Application** using **Docker**, **Terraform**, and **AWS EC2**.

The application consists of:

| Service         | Description                        |
| --------------- | ---------------------------------- |
| Frontend        | User-facing web application        |
| User Service    | User authentication and management |
| Product Service | Product catalog management         |
| Order Service   | Order processing                   |
| Cart Service    | Shopping cart management           |

All services are containerized using Docker, published to Docker Hub, and automatically deployed to AWS infrastructure provisioned with Terraform.

---

# Repository Structure

```text
SkillTest3-ECom-DeployAutomation
│
├── backend
│   ├── user-service
│            ├── Dockerfile 
│   ├── product-service
│            ├── Dockerfile 
│   ├── order-service
│            ├── Dockerfile 
│   └── cart-service
│            ├── Dockerfile 
│
├── frontend
│     ├── Dockerfile 
│
├── terraform
│   ├── provider.tf
│   ├── variables.tf
│   ├── terraform.tfvars
│   ├── main.tf
│   ├── outputs.tf
│   └── userdata.sh
│
├── README.md
└── Original_README.md
```

---

# Project Objectives

* Containerize all microservices
* Push Docker images to Docker Hub
* Provision AWS infrastructure using Terraform
* Deploy all services automatically
* Expose frontend publicly
* Ensure reproducibility using Infrastructure as Code

---

# 🐳 Step 1 – Dockerize Services

Each service contains its own Dockerfile.

Dockerfiles were created for:

* Frontend
* User Service
* Product Service
* Order Service
* Cart Service

---

# 🔨 Step 2 – Build Docker Images

### User Service

```bash
docker build -t user-service:v1 ./backend/user-service
```

### Product Service

```bash
docker build -t product-service:v1 ./backend/product-service
```

### Order Service

```bash
docker build -t order-service:v1 ./backend/order-service
```

### Cart Service

```bash
docker build -t cart-service:v1 ./backend/cart-service
```

### Frontend

```bash
docker build -t frontend-service:v1 ./frontend
```

----

```bash
docker images
```
----

## Run the app locally

<img width="1280" height="800" alt="1" src="localhostrunning.png" />


---

# 📦 Step 3 – Push Images to Docker Hub

Authenticate:

```bash
docker login
```

Tag Images:

```bash
docker tag user-service:v1 chandanbg/e-commercestore:user-service-v1

docker tag product-service:v1 chandanbg/e-commercestore:product-service-v1

docker tag order-service:v1 chandanbg/e-commercestore:order-service-v1

docker tag cart-service:v1 chandanbg/e-commercestore:cart-service-v1

docker tag frontend-service:v1 chandanbg/e-commercestore:frontend-service-v1
```

Push Images:

```bash
docker push chandanbg/e-commercestore:user-service-v1

docker push chandanbg/e-commercestore:product-service-v1

docker push chandanbg/e-commercestore:order-service-v1

docker push chandanbg/e-commercestore:cart-service-v1

docker push chandanbg/e-commercestore:frontend-service-v1
```

<img width="1226" height="607" alt="7" src=docker.png" />

---

# ☁️ Step 4 – Provision AWS Infrastructure

Terraform provisions:

* VPC
* Public Subnet
* Internet Gateway
* Route Table
* Security Group
* Ubuntu EC2 Instance

---


# 🔐 Security Configuration

The Security Group allows:

| Port | Purpose         |
| ---- | --------------- |
| 22   | SSH             |
| 3000 | Frontend        |
| 3001 | User Service    |
| 3002 | Product Service |
| 3003 | Order Service   |
| 3004 | Cart Service    |

---

# ⚙️ Step 5 – Automatic Deployment

Terraform uses:

```bash
userdata.sh
```

to:

1. Install Docker
2. Pull images from Docker Hub
3. Start all containers
4. Expose service ports

Example:

```bash
docker pull chandanbg/e-commercestore:frontend-service-v1

docker run -d \
--name frontend-service \
-p 3000:3000 \
saim2026/e-commercestore:frontend-service-v1
```

---

# 🚀 Step 6 – Deploy Infrastructure

**Initialize Terraform:**

```bash
terraform init
```

----------

**Validate:**

```bash
terraform validate
```

Format:

```bash
terraform fmt
```

**Preview:**

```bash
terraform plan
```

<img width="1190" height="676" alt="9" src="terraform-1.png" />

------

**Deploy:**

```bash
terraform apply -auto-approve
```

---

# 📤 Terraform Outputs

After deployment:

```bash
terraform output
```

Example:

```text
public_ip = 54.xx.xx.xx

frontend_url = http://54.xx.xx.xx:3000
```

---

# 🧪 Step 7 – Verification

### Verify Frontend

Open:

```text
http://PUBLIC_IP:3000
```

Expected:

```text
Frontend is Live
```
<img width="1267" height="671" alt="12" src="terraform-2.png" />

---

### Verify Containers

SSH:

```bash
ssh -i key.pem ubuntu@PUBLIC_IP
```

Check running containers:

```bash
docker ps
```

Expected:

```text
frontend-service
user-service
product-service
order-service
cart-service
```
---

### Verify Backend APIs

```bash
curl localhost:3001
curl localhost:3002
curl localhost:3003
curl localhost:3004
```

Expected responses:

```text
User Service Running

Product Service Running

Order Service Running

Cart Service Running
```

---

# 📊 Deployment Workflow


# Sample Output

```text
terraform output

public_ip = 54.210.xxx.xxx

frontend_url = http://54.210.xxx.xxx:3000
```

Frontend:

```html
Frontend is Live
```

---

# Conclusion

This project successfully demonstrates an end-to-end DevOps workflow by combining:

* Docker Containerization
* AWS Infrastructure Provisioning
* Terraform Automation
* Microservices Deployment
* Infrastructure as Code (IaC)

The solution is fully reproducible, scalable, and follows modern DevOps deployment practices.

----
