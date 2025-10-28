# 3-Tier Application Deployment on AWS EKS with GitOps

This project demonstrates a complete, end-to-end deployment of a 3-tier web application onto a Kubernetes cluster (AWS EKS). It is built following modern DevOps and GitOps principles, incorporating CI/CD, persistent storage, secrets management, robust monitoring, and autoscaling.

The application consists of:
* **Frontend:** React
* **Backend:** NodeJS
* **Database:** MongoDB

## 🏛️ Architecture

The diagram below illustrates the complete architecture, from the user request to the CI/CD pipeline and the services running within the EKS cluster.

![Project Architecture Diagram](three-tier-architecture.drawio.svg)

## ✨ Key Features

* **GitOps Workflow:** Uses **ArgoCD** as a declarative, continuous delivery tool. GitHub is the single source of truth; any changes pushed to the `main` branch are automatically synced to the cluster.
* **Containerization:** The frontend, backend, and database are all containerized using **Docker**.
* **Kubernetes Orchestration:** Deployed on **AWS EKS** (Elastic Kubernetes Service) for a managed, scalable, and resilient control plane.
* **Persistent Storage:** The MongoDB database uses **AWS EBS** (Elastic Block Store) for persistent data storage, managed via the EBS CSI Driver.
* **Secrets Management:** Securely injects database credentials and other secrets into pods using **AWS Secrets Manager** and the Secrets Store CSI Driver.
* **Automated Ingress & DNS:** Publicly exposed using an **AWS Application Load Balancer (ALB)**, which is automatically provisioned and managed by the AWS Load Balancer Controller. The ALB's DNS name is mapped to a custom domain from **GoDaddy**.
* **Monitoring & Observability:** A comprehensive monitoring stack is deployed using **Prometheus** for metrics collection and **Grafana** for visualization and dashboarding.
* **Autoscaling:** The application is configured with autoscaling (e.g., Horizontal Pod Autoscaler) to automatically scale the number of pods based on CPU or memory usage.

## 🛠️ Technology Stack

| Category | Technology |
| :--- | :--- |
| **Cloud Provider** | AWS (Amazon Web Services) |
| **Container Orchestration** | Kubernetes (AWS EKS) |
| **GitOps / CI/CD** | ArgoCD, GitHub |
| **Containerization** | Docker |
| **Application Stack** | React (Frontend), NodeJS (Backend), MongoDB (Database) |
| **Monitoring** | Prometheus, Grafana |
| **AWS Services** | EKS, Application Load Balancer (ALB), EBS, Secrets Manager |
| **Kubernetes Add-ons** | AWS Load Balancer Controller, EBS CSI Driver, Secrets Store CSI Driver |
| **DNS** | GoDaddy |

## 🚀 Deployment Pipeline (GitOps Flow)

1.  A developer makes a change to the application code or Kubernetes manifests and pushes it to the **GitHub** repository.
2.  **ArgoCD**, which is continuously monitoring the repository, detects the new commit.
3.  ArgoCD compares the desired state (from Git) with the current state of the EKS cluster.
4.  It automatically applies the necessary changes (e.g., updating a Deployment, Service, or Ingress) to sync the cluster, completing the deployment with no manual intervention.

## 🌐 Accessing the Application

Once deployed, the application is accessible via the custom DNS name configured in GoDaddy.

1.  The **AWS Load Balancer Controller** automatically provisions an Application Load Balancer (ALB) in response to the Kubernetes `Ingress` object.
2.  This ALB is assigned a unique AWS DNS name (e.g., `k8s-example-alb-1234567890.us-east-1.elb.amazonaws.com`).
3.  A **CNAME** record is created in **GoDaddy** to point the user-friendly domain (e.g., `app.your-domain.com`) to the ALB's DNS name.
4.  Users can then access the React frontend simply by visiting `http://app.your-domain.com`.