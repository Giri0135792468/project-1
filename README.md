# Project 1 — Kubernetes Application Deployment on AWS EKS

## Project Overview

This project demonstrates the deployment and management of a containerized web application on Amazon EKS using Kubernetes.

## What I Implemented

- Containerized the application using Docker
- Built and pushed the Docker image to Docker Hub
- Created a Kubernetes namespace
- Created a Deployment to manage Pods and ReplicaSets
- Configured application replicas and scaling
- Exposed the application using a Kubernetes Service
- Tested application connectivity using a temporary curl client Pod
- Practiced rolling updates and rollbacks
- Used `kubectl rollout undo` to recover the application to a previous stable version
- Managed Kubernetes resources using YAML manifests
- Maintained the project using Git and GitHub

## Technologies

AWS EKS | Kubernetes | Docker | Docker Hub | Git | GitHub | Linux | kubectl

# Kubernetes Hands-On Project 1 — Basic Web Application

## 1. Project Objective

Build and deploy a simple Nginx web application using Docker and Kubernetes on Amazon EKS.

This project introduces the fundamental Kubernetes building blocks:

* Namespace
* Pod
* Deployment
* ReplicaSet
* Labels
* Selectors
* ClusterIP Service
* Scaling
* Rolling Update
* Rollback
* Self-Healing

The project follows this development and deployment workflow:

```text
VS Code
   ↓
Develop Application
   ↓
Docker Build
   ↓
Docker Test Locally
   ↓
Docker Hub
   ↓
GitHub
   ↓
EKS Server
   ↓
kubectl apply
   ↓
Kubernetes
```

---

# 2. Application

The application is a simple HTML page served by Nginx.

### Project structure

```text
project-1/
│
├── index.html
├── Dockerfile
└── k8s/
    ├── namespace.yaml
    ├── deployment.yaml
    └── service.yaml
```

---

# 3. Application Code

## index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Kubernetes Project 1</title>
</head>
<body>
    <h1>Hello from Kubernetes Project 1</h1>
    <p>This application is running inside a Docker container.</p>
</body>
</html>
```

---

# 4. Dockerfile

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

The Dockerfile uses the lightweight Nginx Alpine image and copies our HTML file into Nginx's default web directory.

---

# 5. Build Docker Image

```bash
docker build -t k8s-project-1:v1 .
```

Check the image:

```bash
docker images
```

---

# 6. Test Application Locally

Run the container:

```bash
docker run -d --name k8s-project-1 -p 8080:80 k8s-project-1:v1
```

Check:

```bash
docker ps
```

Test:

```bash
curl http://localhost:8080
```

The application can also be opened in a browser:

```text
http://localhost:8080
```

---

# 7. Docker Hub

Tag the image:

```bash
docker tag k8s-project-1:v1 <dockerhub-username>/k8s-project-1:v1
```

Push:

```bash
docker push <dockerhub-username>/k8s-project-1:v1
```

Kubernetes will later pull this image from Docker Hub.

---

# 8. GitHub

The complete project is maintained in GitHub.

The repository contains:

```text
index.html
Dockerfile
k8s/
```

The GitHub repository is used to transfer the project configuration to the EKS server.

---

# 9. EKS Deployment

The repository is cloned/pulled onto the EKS server.

```bash
git clone <github-repository-url>
```

or, for an existing repository:

```bash
git pull origin main
```

---

# 10. Namespace

The application is deployed into its own namespace:

```text
project-1
```

## namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: project-1
```

Apply:

```bash
kubectl apply -f k8s/namespace.yaml
```

Verify:

```bash
kubectl get namespace project-1
```

---

# 11. Deployment

The Deployment manages the application Pods.

## deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: project-1-app
  namespace: project-1

spec:
  replicas: 2

  selector:
    matchLabels:
      app: project-1

  template:
    metadata:
      labels:
        app: project-1

    spec:
      containers:
        - name: nginx
          image: <dockerhub-username>/k8s-project-1:v1
          ports:
            - containerPort: 80
```

Apply:

```bash
kubectl apply -f k8s/deployment.yaml
```

---

# 12. Deployment → ReplicaSet → Pods

The Deployment does not directly manage the Pods.

The relationship is:

```text
Deployment
     ↓
ReplicaSet
     ↓
Pods
```

The Deployment creates a ReplicaSet.

The ReplicaSet creates and maintains the required number of Pods.

Because:

```yaml
replicas: 2
```

Kubernetes maintains two Pods.

Check the Deployment:

```bash
kubectl get deployment -n project-1
```

Check the ReplicaSet:

```bash
kubectl get replicaset -n project-1
```

Check the Pods:

```bash
kubectl get pods -n project-1 -o wide
```

---

# 13. Labels and Selectors

The Pods have:

```yaml
labels:
  app: project-1
```

The Deployment uses:

```yaml
selector:
  matchLabels:
    app: project-1
```

The Service also uses:

```yaml
selector:
  app: project-1
```

This creates the connection between Kubernetes resources.

```text
app: project-1
       │
       ├── Deployment
       │
       ├── ReplicaSet
       │
       ├── Pod
       │
       └── Service
```

---

# 14. Service

Pods are temporary and their IP addresses can change.

A Service provides a stable internal endpoint.

## service.yaml

```yaml
apiVersion: v1
kind: Service

metadata:
  name: project-1-service
  namespace: project-1

spec:
  type: ClusterIP

  selector:
    app: project-1

  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

Apply:

```bash
kubectl apply -f k8s/service.yaml
```

Check:

```bash
kubectl get svc -n project-1
```

---

# 15. Service Traffic Flow

The Service uses the label:

```text
app: project-1
```

to find the application Pods.

The traffic flow is:

```text
Client Pod
    ↓
project-1-service
    ↓
Service selector
    ↓
Pod 1
or
Pod 2
```

The Service provides a stable ClusterIP even though the individual Pod IPs can change.

---

# 16. Testing ClusterIP

Because ClusterIP is internal to the Kubernetes cluster, we tested it from another Pod.

Create a temporary test client:

```bash
kubectl run test-client \
  --image=curlimages/curl \
  -n project-1 \
  --rm -it \
  -- sh
```

Inside the container:

```bash
curl http://project-1-service
```

The application returned the HTML response.

Exit:

```bash
exit
```

---

# 17. Manual Scaling

Initially:

```yaml
replicas: 2
```

We tested scaling to three Pods:

```bash
kubectl scale deployment project-1-app --replicas=3 -n project-1
```

Verify:

```bash
kubectl get pods -n project-1
```

Kubernetes created three Pods.

We then returned the Deployment to two replicas:

```bash
kubectl scale deployment project-1-app --replicas=2 -n project-1
```

---

# 18. Rolling Update

We created application version 2.

```text
v1
 ↓
Modify application
 ↓
Build v2 Docker image
 ↓
Push v2 to Docker Hub
 ↓
Update Deployment
 ↓
Kubernetes rolling update
 ↓
v2
```

The Deployment image was changed from:

```text
k8s-project-1:v1
```

to:

```text
k8s-project-1:v2
```

Apply:

```bash
kubectl apply -f k8s/deployment.yaml
```

Monitor:

```bash
kubectl rollout status deployment/project-1-app -n project-1
```

During the update, Kubernetes created a new ReplicaSet for v2 and gradually replaced the v1 Pods.

---

# 19. Rollback

We tested Deployment rollback.

View history:

```bash
kubectl rollout history deployment/project-1-app -n project-1
```

Rollback:

```bash
kubectl rollout undo deployment/project-1-app -n project-1
```

Check:

```bash
kubectl rollout status deployment/project-1-app -n project-1
```

Verify the image:

```bash
kubectl describe deployment project-1-app -n project-1 | grep -i image
```

The application returned to:

```text
k8s-project-1:v1
```

---

# 20. Self-Healing

We intentionally deleted one application Pod.

```bash
kubectl delete pod <pod-name> -n project-1
```

The ReplicaSet detected that the desired number of Pods was no longer available.

Because the Deployment required:

```text
2 Pods
```

Kubernetes automatically created a replacement Pod.

The final state returned to:

```text
2 Running Pods
```

The process is:

```text
2 Pods desired
     ↓
1 Pod deleted
     ↓
Only 1 Pod remains
     ↓
ReplicaSet detects mismatch
     ↓
New Pod created
     ↓
2 Pods Running
```

This is Kubernetes self-healing.

---

# 21. Final Architecture

```text
                         GitHub
                           │
                           │ git pull
                           ▼
                     EKS Server
                           │
                           ▼
                  project-1 Namespace
                           │
                           ▼
                      Deployment
                           │
                           ▼
                      ReplicaSet
                           │
                 ┌─────────┴─────────┐
                 ▼                   ▼
               Pod 1               Pod 2
                 │                   │
                 └─────────┬─────────┘
                           │
                    project-1-service
                      ClusterIP :80
                           │
                           ▼
                       Internal
                       Cluster
                       Traffic
```

The application image is stored in:

```text
Docker Hub
```

The project source and Kubernetes manifests are stored in:

```text
GitHub
```

---

# 22. Concepts Covered in Project 1

| Concept               | Hands-on |
| --------------------- | -------- |
| Namespace             | ✅        |
| Pod                   | ✅        |
| Deployment            | ✅        |
| ReplicaSet            | ✅        |
| Labels                | ✅        |
| Selectors             | ✅        |
| ClusterIP Service     | ✅        |
| Service → Pod routing | ✅        |
| Manual scaling        | ✅        |
| Rolling update        | ✅        |
| Rollback              | ✅        |
| Self-healing          | ✅        |
| Docker                | ✅        |
| Docker Hub            | ✅        |
| GitHub                | ✅        |
| EKS                   | ✅        |

---

# 23. Concepts Intentionally NOT Covered Yet

We will introduce these in later projects instead of putting everything into Project 1:

```text
ConfigMap
Secret
Liveness Probe
Readiness Probe
Startup Probe
Requests / Limits
HPA
Node Affinity
Taints / Tolerations
PV / PVC
StorageClass
EBS CSI
EFS CSI
RBAC
ServiceAccount
Pod IAM
EKS Pod Identity
SecurityContext
NetworkPolicy
Ingress
AWS Load Balancer Controller
ALB
PDB
StatefulSet
DaemonSet
Jobs
CronJobs
```

This keeps each project focused and gives us hands-on experience with **every individual Kubernetes concept** across the complete project series.

---

# 24. Re-running Project 1

The project can be reproduced on an EKS environment by:

```text
GitHub repository
       ↓
Clone / Pull
       ↓
Create project-1 namespace
       ↓
Apply namespace.yaml
       ↓
Apply deployment.yaml
       ↓
Apply service.yaml
       ↓
Kubernetes pulls image from Docker Hub
       ↓
Application runs
```

Project 1 is now complete.

**Next: Project 2 — ConfigMap + Secret**
