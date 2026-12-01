# Three-Tier Java Application on AWS EC2, K3s & Jenkins

<p align="left">
  <img src="[https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)" alt="AWS EC2" />
  <img src="[https://img.shields.io/badge/Kubernetes_K3s-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white](https://img.shields.io/badge/Kubernetes_K3s-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)" alt="K3s" />
  <img src="[https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)" alt="Jenkins" />
  <img src="[https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)" alt="Docker" />
  <img src="[https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)" alt="Spring Boot" />
  <img src="[https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)" alt="Nginx" />
  <img src="[https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)" alt="MySQL" />
</p>

## Project Summary

This project deploys a containerized three-tier Java web application on a self-managed K3s Kubernetes cluster running on AWS EC2 in `ap-south-1`. The stack separates traffic across an Nginx frontend (`NodePort 30080`), a Java Spring Boot REST API (`8080`), and a MySQL (`3306`) database with persistent storage. Infrastructure runs across three Ubuntu EC2 nodes: a `t3.small` K3s control-plane node (`ip-172-31-34-211`), a `t3.micro` K3s worker node, and a dedicated `t3.micro` Jenkins server.

Code changes pushed to GitHub trigger a Jenkins pipeline that builds Docker images, pushes updated tags to Docker Hub (`poonamcloud/three-tier-frontend`), and applies Kubernetes manifests (`k8s/`) to the cluster. Cluster health, pod readiness, and resource consumption are tracked using `kubectl top`, the `/api/health` endpoint, and AWS CloudWatch, with instances stopped post-demo to keep compute costs zero.

---

## System Architecture

```mermaid
flowchart LR
    User["Browser / Client<br/>HTTP :30080"] --> NodePort["K3s NodePort Service<br/>30080 -> 80"]
    subgraph AWS["AWS VPC (ap-south-1)"]
        subgraph K3s["K3s Cluster (Master: t3.small | Worker: t3.micro)"]
            NodePort --> FE["Frontend Pod<br/>Nginx"]
            FE -->|"/api/*"| BE["Backend Pod<br/>Spring Boot :8080"]
            BE -->|"JDBC :3306"| DB[("Database Pod<br/>MySQL 8")]
            DB --- PVC[("Persistent Volume<br/>EBS")]
        end
        Mon["Monitoring<br/>kubectl top + CloudWatch"] -.-> K3s
    end
```

---

## CI/CD Workflow Map

```mermaid
flowchart TD
    A["1. Developer Push<br/>GitHub (main branch)"] --> B["2. Jenkins Pipeline<br/>EC2 (t3.micro :8080)"]
    B --> C["3. Maven & Docker Build<br/>Package JAR & Container Images"]
    C --> D["4. Push Images<br/>Docker Hub Registry"]
    D --> E["5. Deploy to K3s<br/>kubectl apply -f k8s/"]
    E --> F["6. Verify Rollout<br/>Pods 1/1 Running & /api/health"]
```

---

## Infrastructure & Stack Details

| Layer | Technology | Configuration / Endpoint |
| :--- | :--- | :--- |
| **Compute** | AWS EC2 (`ap-south-1`) | `k8s-master-node` (`t3.small`), `k8s-worker-node` (`t3.micro`), `jenkins-cicd-server` (`t3.micro`) |
| **Orchestration** | K3s (Lightweight Kubernetes) | Control plane `ip-172-31-34-211`, single-node/worker scheduling |
| **Frontend** | Nginx | `poonamcloud/three-tier-frontend:latest`, exposed via `NodePort 30080` |
| **Backend** | Java / Spring Boot | Internal `ClusterIP` on port `8080` (`/api/health`, `/api/items`) |
| **Database** | MySQL | Internal service on port `3306` with persistent storage |
| **CI/CD** | GitHub + Jenkins + Docker Hub | Automated build, image push, and `kubectl` manifest rollout |
| **Observability** | Kubernetes Metrics + CloudWatch | `kubectl top nodes`, `kubectl top pods`, backend DB health probe |

---

## Operations & Verification Commands

```bash
kubectl get nodes -o wide
kubectl get pods -o wide
kubectl get svc
kubectl top nodes
kubectl top pods
curl http://<EC2-PUBLIC-IP>:30080/api/health
```

---

## Deployment & Verification Screenshots

### Repository & Source Control
![GitHub Repository Created](screenshots/01-github-repo-created.png.png)
![GitHub Code Pushed](screenshots/02-github-code-pushed.png.png)

### Jenkins CI/CD & K3s Cluster State
![Jenkins Pipeline Success](screenshots/03-jenkins-pipeline-success.png.png)
![Kubernetes Pods and Services](screenshots/04-k8s-pods-and-services.png.png)

### API, Database & Live UI Verification
![App API and DB Verified](screenshots/05-app-api-and-db-verified.png.png)
![App Browser UI Working](screenshots/06-app-browser-ui-working.png.png)

### Resource Monitoring
![K8s Metrics Monitoring](screenshots/07-k8s-metrics-monitoring.png.png)
