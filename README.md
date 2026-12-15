# Kubernetes-Project-
Kubernetes-Project-Blood Bank-APP
# 🩸 End-to-End DevSecOps & GitOps Deployment: Blood Bank Management System on AWS
 
An end-to-end automated CI/CD and GitOps project deploying a multi-tier **Blood Bank Web Application** (Frontend/Backend + MySQL Database) on an **AWS Kubernetes (kOps)** cluster using **Jenkins**, **SonarQube**, **Trivy**, **Docker Hub**, and **ArgoCD**.
 
---
 
## 🏗️ Architecture & Tech Stack
 
* **Cloud Provider:** AWS (EC2, EBS for Persistent Volumes, S3 for kOps State Store, Classic/Network Load Balancers)
* **Kubernetes Cluster:** Self-managed multi-node Kubernetes cluster provisioned via **kOps**
* **CI Pipeline (DevSecOps):**
  * **Jenkins:** Automated build, test, scan, and push pipeline
  * **SonarQube:** Static Application Security Testing (SAST) & Code Quality Gates
  * **Trivy:** Container vulnerability scanning for application and database Docker images
  * **Docker Hub:** Private container registry (`ganaviv/zomatoapp`)
* **CD / GitOps:** **ArgoCD** (configured via Web UI with Auto-Sync, Prune, and Self-Heal)
* **Cluster Add-ons & Kubernetes Resources:**
  * **Workloads:** `Deployment` (3 web replicas) & `StatefulSet` (MySQL with AWS EBS PVC using `subPath: mysql`)
  * **Networking & Traffic:** `ClusterIP` Service, Headless Service (`clusterIP: None`), `NGINX Ingress Controller`, and `Ingress`
  * **Security & Governance:** `NetworkPolicy` (Pod & Namespace isolation), `ResourceQuota`, `Secret` (`Opaque` & `docker-registry`), and `ConfigMap`
  * **Availability & Autoscaling:** `Metrics Server`, `HorizontalPodAutoscaler` (HPA), and `PodDisruptionBudget` (PDB)
 
---
 
## 📂 Repository Structure
 
```text
bloodbank/
├── Dockerfile                  # Web application Docker image build instructions
├── index.html / app files      # Blood Bank web application source code
├── database/
│   └── Dockerfile              # MySQL 5.7 database image build instructions
├── Jenkinsfile                 # Declarative CI pipeline (SonarQube, Trivy, Docker Push)
├── installations/              # Cluster setup scripts (kOps, Jenkins, ArgoCD, Ingress, Metrics)
└── blood-bank/                 # Kubernetes manifests synced by ArgoCD
    ├── app-service.yaml        # ClusterIP Service for web deployment
    ├── configmap.yaml          # Database host and port configuration
    ├── db-service.yaml         # Headless Service (mysqldb) for StatefulSet
    ├── deployment.yaml         # 3-replica web application Deployment
    ├── hpa.yaml                # Horizontal Pod Autoscaler (3 to 8 replicas @ 50% CPU)
    ├── ingress.yaml            # NGINX Ingress routing external traffic to web service
    ├── networkpolicy.yaml      # Ingress/Egress isolation between Ingress, Web, DB, and DNS
    ├── pdb.yaml                # PodDisruptionBudget (minAvailable: 2)
    ├── resourcequota.yaml      # Namespace CPU, memory, and pod limits
    ├── secrets.yml             # Base64-encoded DB credentials (use placeholders in public repos)
    └── statefulset.yaml        # MySQL StatefulSet with 1Gi EBS PersistentVolumeClaim



OUTPUT OF THE PROJECT 

<img width="1907" height="920" alt="image" src="https://github.com/user-attachments/assets/0ce441b1-eff7-43ad-b7bb-984cc3d62b7c" />



<img width="1555" height="573" alt="image" src="https://github.com/user-attachments/assets/1fbc0974-86c3-4bd0-bcef-dd51063e8642" />



<img width="1888" height="990" alt="image" src="https://github.com/user-attachments/assets/39d6d723-d45d-46e2-ac44-3f219c0fa05b" />



<img width="900" height="528" alt="image" src="https://github.com/user-attachments/assets/a4fb7349-b579-47e4-9529-ba3424dd13d9" />
