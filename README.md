# Kubernetes Fundamentals Lab

## Overview

Deployed a containerized NGINX application using Kubernetes core resources including namespaces, deployments, pods, and services.

This project demonstrates foundational Kubernetes operations, workload deployment, service exposure, and cluster validation using kubectl.

---

## Architecture

```text
User
   ↓
Kubernetes NodePort Service
   ↓
NGINX Deployment
   ↓
NGINX Pods
```

---

## Technologies

- Kubernetes
- Minikube
- kubectl
- NGINX
- YAML
- VS Code

---

## Implementation

- Created a dedicated Kubernetes namespace
- Created an NGINX deployment
- Configured multiple pod replicas
- Exposed the deployment using a NodePort service
- Validated Kubernetes resources with kubectl
- Confirmed browser access to the deployed application

---

## Commands Used

```bash
minikube start
kubectl version --client
kubectl apply -f namespace.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get all -n devops-lab
minikube service nginx-service -n devops-lab
```

---

## Screenshots

### kubectl Version

![kubectl Version](screenshots/kubectl-version.png)

### Namespace Configuration

![Namespace YAML](screenshots/namespace-yaml.png)

### Deployment Configuration

![Deployment YAML](screenshots/deployment-yaml.png)

### Service Configuration

![Service YAML](screenshots/service-yaml.png)

### Kubernetes Resources

![Kubernetes Resources](screenshots/kubectl-get-all.png)

### Browser Validation

![Browser Validation](screenshots/browser-validation.png)

### Project Structure

![Project Structure](screenshots/project-structure.png)

---

## Key Outcomes

- Deployed Kubernetes workloads
- Managed namespaces and services
- Exposed an application through Kubernetes networking
- Validated running pods and deployments
- Practiced Kubernetes YAML configuration