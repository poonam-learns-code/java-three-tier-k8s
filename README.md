# Three-Tier Java Application on AWS EC2, K3s & Jenkins

A three-tier Java application (**Nginx** frontend, **Spring Boot** backend, and **MySQL** database) containerized with Docker, deployed on a **K3s** Kubernetes cluster hosted on **AWS EC2**, automated via a **Jenkins CI/CD** pipeline, and monitored using Kubernetes metrics (`kubectl top`), health checks, and AWS CloudWatch.

## Architecture Overview

- **Frontend Tier:** Nginx (`poonamcloud/three-tier-frontend:latest`) exposed via a `NodePort` service on port `30080`.
- **Backend Tier:** Java Spring Boot service (`8080`) handling `/api/health` and `/api/items`.
- **Database Tier:** MySQL (`3306`) storing persistent items.
- **Infrastructure & CI/CD:** GitHub (`poonam-learns-code/java-three-tier-k8s`), Jenkins pipeline, and AWS EC2 (`ap-south-1`: `k8s-master-node` `t3.small`, `jenkins-cicd-server` `t3.micro`, `k8s-worker-node` `t3.micro`).
- **Monitoring:** `kubectl top nodes`, `kubectl top pods`, `/api/health`, and AWS CloudWatch.

## CI/CD & Deployment Flow

1. Push application code and Kubernetes manifests (`k8s/`) to GitHub `main`.
2. Run the Jenkins pipeline to build Docker images and push to Docker Hub.
3. Apply Kubernetes manifests to the K3s cluster (`ip-172-31-34-211`) using `kubectl`.
4. Verify pods (`1/1 Running`), API/database data, and live app on `http://<EC2-PUBLIC-IP>:30080`.

## Useful Commands
## Screenshots


![GitHub Repository Created](screenshots/01-github-repo-created.png.png)
![GitHub Code Pushed](screenshots/02-github-code-pushed.png.png)
![Jenkins Pipeline Success](screenshots/03-jenkins-pipeline-success.png.png)
![Kubernetes Pods and Services](screenshots/04-k8s-pods-and-services.png.png)
![App API and DB Verified](screenshots/05-app-api-and-db-verified.png.png)
![App Browser UI Working](screenshots/06-app-browser-ui-working.png.png)
![K8s Metrics Monitoring](screenshots/07-k8s-metrics-monitoring.png.png)