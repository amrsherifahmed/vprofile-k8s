# Deploying a Multi-Tier Web Application on Kubernetes

![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.31-blue?logo=kubernetes)
![Docker](https://img.shields.io/badge/Docker-Images-blue?logo=docker)
![kubeadm](https://img.shields.io/badge/Cluster-kubeadm-blue)
![Calico](https://img.shields.io/badge/CNI-Calico-orange)

---

## Overview

Production-grade Kubernetes deployment of the **VProfile** multi-tier Java web application, deployed on a **kubeadm** cluster with 3 nodes. This project translates a Docker Compose setup into Kubernetes manifests with health checks, resource limits, persistent storage, and service discovery.

---

## Architecture
                    [ User / Browser ]
                            |
                      | HTTP (Port 30080)
                            ▼
                 ┌──────────────────┐
                 │  Nginx Service   │
                 │   (NodePort)     │
                 └────────┬─────────┘
                          |
                 ┌────────▼─────────┐
                 │   Nginx Pods     │
                 │   (2 Replicas)   │
                 └────────┬─────────┘
                          |
                 ┌────────▼─────────┐
                 │  App Service     │
                 │  (ClusterIP)     │
                 └────────┬─────────┘
                          |
                 ┌────────▼─────────┐
                 │  Tomcat Pods     │
                 │  (2 Replicas)    │
                 └────────┬─────────┘
                 |        |        |
          ┌──────▼──┐ ┌──▼─────┐ ┌▼────────┐
          │ MariaDB  │ │Memcach.│ │RabbitMQ │
          │ (Stateful│ │(Deploy)│ │(Deploy) │
          │  Set)    │ │        │ │         │
          └──────────┘ └────────┘ └─────────┘
          │ PV (5Gi) │             │ PV (3Gi)│
          └──────────┘             └─────────┘

---

## Cluster Setup

| Node | Role | IP | Resources |
|------|------|----|-----------|
| master | Control Plane | 192.168.56.50 | 2 CPU, 2 GB RAM |
| worker1 | Worker | 192.168.56.51 | 2 CPU, 2 GB RAM |
| worker2 | Worker | 192.168.56.52 | 2 CPU, 2 GB RAM |

**Cluster Components:**
- **Container Runtime:** containerd
- **Network Plugin:** Calico
- **Kubernetes Version:** v1.31

---

## Application Components

| Component | Type | Image | Port | Replicas | Storage |
|-----------|------|-------|------|----------|---------|
| **Nginx** | Deployment | amrsherif7/vprofile-nginx:v1 | 80 (NodePort 30080) | 2 | — |
| **Tomcat App** | Deployment | amrsherif7/vprofile-app:v2 | 8080 (ClusterIP) | 2 | — |
| **MariaDB** | StatefulSet | mariadb:10.11 | 3306 (Headless) | 1 | 5Gi PV |
| **Memcached** | Deployment | memcached:1.6-alpine | 11211 (ClusterIP) | 1 | — |
| **RabbitMQ** | Deployment | rabbitmq:3.13-alpine | 5672 (ClusterIP) | 1 | 3Gi PV |

---

## Project Structure

vprofile-k8s/
├── namespace.yml # vprofile namespace
├── secrets/
│ ├── db-secret.yml # MariaDB root password
│ └── rabbitmq-secret.yml # RabbitMQ credentials
├── configmaps/
│ ├── app-configmap.yml # App connection settings
│ └── nginx-configmap.yml # Nginx reverse proxy config
├── database/
│ ├── mariadb-pv.yml # Persistent Volume (5Gi on worker1)
│ ├── mariadb-service.yml # Headless Service
│ └── mariadb-statefulset.yml # StatefulSet with probes
├── cache/
│ ├── memcached-deployment.yml # Deployment with resource limits
│ └── memcached-service.yml # ClusterIP Service
├── queue/
│ ├── rabbitmq-pv.yml # Persistent Volume (3Gi on worker2)
│ ├── rabbitmq-pvc.yml # Persistent Volume Claim
│ ├── rabbitmq-deployment.yml # Deployment with probes
│ └── rabbitmq-service.yml # ClusterIP Service
├── backend/
│ ├── app-deployment.yml # 2-replica Tomcat with probes
│ └── app-service.yml # ClusterIP Service
├── frontend/
│ ├── nginx-deployment.yml # 2-replica Nginx with probes
│ └── nginx-service.yml # NodePort Service (30080)
├── .gitignore
└── README.md


---

## Kubernetes Concepts Used

| Concept | Where | Purpose |
|---------|-------|---------|
| **Namespace** | namespace.yml | Isolate all vprofile resources |
| **Deployment** | Nginx, Tomcat, Memcached, RabbitMQ | Manage stateless pod replicas |
| **StatefulSet** | MariaDB | Stable identity and persistent storage for database |
| **Service (ClusterIP)** | App, Memcached, RabbitMQ | Internal service discovery |
| **Service (Headless)** | MariaDB | Direct pod DNS for StatefulSet |
| **Service (NodePort)** | Nginx | External access on port 30080 |
| **ConfigMap** | App settings, Nginx config | Externalized configuration |
| **Secret** | DB password, RabbitMQ credentials | Sensitive data management |
| **PersistentVolume** | MariaDB, RabbitMQ | Durable storage on worker nodes |
| **PersistentVolumeClaim** | MariaDB (via template), RabbitMQ | Storage requests |
| **Readiness Probe** | All services | Traffic routing only to healthy pods |
| **Liveness Probe** | All services | Auto-restart unhealthy containers |
| **Resource Limits** | All services | Prevent resource exhaustion |

---

## Prerequisites

- 3 Ubuntu Server 22.04 VMs (Vagrant + VirtualBox or bare metal)
- kubeadm, kubelet, kubectl installed on all nodes
- containerd as container runtime
- Calico network plugin
- Docker Hub account (for custom images)

---

## Deployment

### 1. Set up the cluster (on all nodes)

```bash
# Disable swap
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# Install containerd, kubeadm, kubelet, kubectl
# (see cluster setup docs)
```

### 2. Initialize master

```bash
sudo kubeadm init --apiserver-advertise-address=192.168.56.50 --pod-network-cidr=10.244.0.0/16
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
```

### 3. Join workers

```bash
sudo kubeadm join 192.168.56.50:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

### 4. Deploy the application

```bash
# Apply in dependency order
kubectl apply -f namespace.yml
kubectl apply -f secrets/
kubectl apply -f configmaps/

# Create mariadb-init ConfigMap from SQL file
kubectl create configmap mariadb-init --from-file=db_backup.sql=database/init.sql -n vprofile

kubectl apply -f database/
kubectl apply -f cache/
kubectl apply -f queue/
kubectl apply -f backend/
kubectl apply -f frontend/
```

### 5. Verify

```bash
kubectl get all -n vprofile
kubectl get pods -n vprofile -o wide
```

### 6. Access the application

http://192.168.56.51:30080
http://192.168.56.52:30080


**Login:** admin_vp / admin_vp

---

## Useful Commands

```bash
# Watch all pods
kubectl get pods -n vprofile -w

# Check pod logs
kubectl logs <pod-name> -n vprofile --tail 50

# Exec into a pod
kubectl exec -it <pod-name> -n vprofile -- bash

# Check which node pods are on
kubectl get pods -n vprofile -o wide

# Scale a deployment
kubectl scale deployment app --replicas=3 -n vprofile

# Restart a deployment
kubectl rollout restart deployment nginx -n vprofile

# Delete everything
kubectl delete namespace vprofile
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Pod stuck in Pending | No PV available | Create PersistentVolume on worker node |
| "unable to upgrade connection" | Kubelet using wrong IP | Set `--node-ip` in `/etc/default/kubelet` |
| App CrashLoopBackOff | Liveness probe too aggressive | Increase `initialDelaySeconds` |
| RABBITMQ_PORT conflict | K8s auto-injects service env vars | Rename service to avoid conflicts |
| 502 Bad Gateway on Nginx | App not ready yet | Wait for app readiness probe to pass |

---

## Docker Compose to Kubernetes Migration

This project is a migration from Docker Compose to Kubernetes:

| Docker Compose | Kubernetes |
|---------------|------------|
| `docker-compose.yml` | Multiple YAML manifests |
| `services:` | Deployments + Services |
| `volumes:` | PV + PVC |
| `secrets:` | Kubernetes Secrets |
| `environment:` | ConfigMaps |
| `depends_on:` | Readiness Probes |
| `healthcheck:` | livenessProbe + readinessProbe |
| `restart: unless-stopped` | Built-in (always restarts) |
| Single host | Multi-node cluster |
| Manual scaling | `kubectl scale` or HPA |

---

## Built With

| Technology | Version | Purpose |
|-----------|---------|---------|
| Kubernetes | v1.31 | Container orchestration |
| kubeadm | v1.31 | Cluster bootstrapping |
| Calico | v3.27 | Pod networking (CNI) |
| containerd | Latest | Container runtime |
| MariaDB | 10.11 | Relational database |
| Memcached | 1.6 | In-memory caching |
| RabbitMQ | 3.13 | Message broker |
| Tomcat | 9.0 | Java application server |
| Nginx | Latest | Reverse proxy |
| Vagrant | Latest | VM provisioning (dev) |
