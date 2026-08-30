# Kubernetes PHP + MySQL Cluster on AWS

A 4-node Kubernetes cluster built from scratch with `kubeadm` on AWS EC2, running a containerized PHP + MySQL login app behind an NGINX Ingress Controller.

I wanted to actually understand how a multi-node cluster works under the hood instead of just clicking through EKS or GKE. Ended up learning a lot more than I expected, especially once I hit a PHP session bug that only showed up after scaling past one pod.

## Architecture

```text
Browser
  │
  ▼
Laptop hosts file (myapp.test → EC2 public IP)
  │
  ▼
AWS Security Group (port 31844 open)
  │
  ▼
Worker Node NodePort (31844)
  │
  ▼
NGINX Ingress Controller
  │
  ▼
Ingress rule (host: myapp.test → myapp-service)
  │
  ▼
myapp-service (ClusterIP, load-balances across 4 pods)
  │
  ├──► Pod 1 ─┐
  ├──► Pod 2 ─┤
  ├──► Pod 3 ─┼─► reads DB_HOST env var
  └──► Pod 4 ─┘
        │
        ▼
  mysql-service (ClusterIP)
        │
        ▼
  mysql-deployment (1 pod)
        │
        ▼
  mysql-pvc (persistent storage)
```

Cluster setup:

* 1 control-plane node
* 3 worker nodes
* Flannel for pod networking
* 4 replicas of the PHP app
* 1 MySQL pod with persistent storage

## What's in here

* Multi-node cluster built with `kubeadm`, not a managed service
* NGINX Ingress Controller for hostname-based routing
* Custom Dockerfile for the PHP app, pushed to Docker Hub
* `Deployment`, `Service`, `Ingress`, `Secret`, `ConfigMap`, `PersistentVolume`, and `PersistentVolumeClaim` resources, all wired together
* DB credentials passed in through env vars, not hardcoded
* Tested load balancing, scaling, and self-healing by killing pods and watching them come back

## The session bug

This was the part of the project that actually taught me something.

Everything worked fine with a single pod. The second I scaled the PHP deployment to more replicas, logins got flaky — sometimes you'd hit login, get bounced back to the login page, refresh, and suddenly you were logged in. Classic symptom, took me a minute to place it: PHP stores session data on local disk by default, and each pod has its own disk.

```text
User logs in
     │
     ▼
Pod 1 creates session
     │
     ▼
Next request goes to Pod 3
     │
     ▼
Pod 3 has no idea who you are
```

Fix was to write a custom PHP `SessionHandlerInterface` that stores sessions in MySQL instead of the filesystem, so every pod is reading/writing from the same place regardless of which one handles a given request. Once that was in, refreshing the page and getting served by a different pod (visible via a "served by" label on the welcome page) stopped breaking the session.

## Tech Stack

* Kubernetes
* kubeadm
* AWS EC2
* Docker
* NGINX Ingress Controller
* PHP 8.2
* MySQL 8.0
* Flannel CNI

## Screenshots

## Cluster overview
![4-node cluster, all nodes Ready](Nodes.png)

## Pod distribution across workers
![Pods spread across 3 worker nodes](Pods.png)

## NGINX Ingress Controller
![Ingress Controller running with NodePort mapping](Ingress-Controller.png)

## Persistent storage
![mysql-pvc bound to mysql-pv](Storage.png)

## Application flow

**Register**
![Register page](Register-Page.png)

**Log in**
![Login page](Login-page.png)

**Welcome page**
![Welcome page showing logged-in user and serving pod](Welcome-page.png)

## Load balancing across pods
Same user, different pod serving each request — proof the MySQL-backed session store works correctly across replicas.

![Load balancing example 1](LoadBalancing-1.png)
![Load balancing example 2](LB-2.png)

## Self-healing demonstration
A pod was manually deleted; Kubernetes automatically detected the missing replica and created a new one to restore the desired state of 4 running pods.

![Pod deleted and automatically replaced](Self-Healing.png)

## Project Structure

```text
├── myapp-php/
│   ├── Dockerfile
│   ├── db.php
│   ├── session_handler.php
│   ├── register.php
│   ├── login.php
│   ├── welcome.php
│   ├── logout.php
│   └── index.php
│
└── k8s/
    ├── mysql-secret.yaml
    ├── mysql-config.yaml
    ├── mysql-pvc.yaml
    ├── mysql-pv.yaml
    ├── mysql-deployment.yaml
    ├── mysql-service.yaml
    ├── myapp-deployment.yaml
    ├── myapp-service.yaml
    └── myapp-ingress.yaml
```

# Setup

## 1. Provision the cluster

Spin up 4 EC2 instances — 1 control plane, 3 workers.

Open up the security group so the nodes can talk to each other, plus whatever NodePort you're using.

Install `containerd`, `kubelet`, and `kubeadm` on all four.

## 2. Initialize the control plane

On the control-plane node:

```bash
sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --apiserver-advertise-address=<MASTER_PRIVATE_IP>

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

Then run the `kubeadm join` command it spits out on each worker node.

## 3. Install the NGINX Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/baremetal/deploy.yaml
```

## 4. Build and push the app image
<img width="1356" height="712" alt="Register-Page" src="https://github.com/user-attachments/assets/707a827e-6a04-4572-9644-faf97eae9ebf" />

```bash
cd myapp-php

docker build -t priyazinzu/myapp-php:1.0 .

docker push priyazinzu/myapp-php:1.0
```

## 5. Deploy everything

```bash
cd k8s

kubectl apply -f mysql-secret.yaml
kubectl apply -f mysql-config.yaml
kubectl apply -f mysql-pv.yaml
kubectl apply -f mysql-pvc.yaml
kubectl apply -f mysql-deployment.yaml
kubectl apply -f mysql-service.yaml

kubectl apply -f myapp-deployment.yaml
kubectl apply -f myapp-service.yaml
kubectl apply -f myapp-ingress.yaml
```

## 6. Access it

Point `myapp.test` at the EC2 instance's public IP in your local hosts file, then hit:

```text
http://myapp.test:<ingress-nodeport>/register.php
```

---

Biggest thing I took away from this: scaling isn't just "add more pods." The app worked great at 1 replica and quietly broke at 4, because I hadn't thought about where state lived. Moving sessions into MySQL was a small code change but it's the difference between a toy deployment and something that actually behaves correctly under load balancing.
