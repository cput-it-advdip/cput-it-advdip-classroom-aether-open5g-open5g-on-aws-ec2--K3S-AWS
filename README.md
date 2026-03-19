# K3s Cluster Deployment on AWS Infrastructure
**Name:** [Insert Name Here]  
**Student Number:** [Insert Student Number]  
**Course:** Advanced Diploma in IT (Communication Networks)

---

## 1. Project Overview
This repository documents the successful deployment of a lightweight, multi-node Kubernetes cluster using **K3s** on AWS EC2. The objective was to establish a functional hybrid cloud environment capable of orchestrating containerized workloads, a foundational requirement for modern 5G and Edge computing architectures.

### Architecture Highlights
* **Distribution:** K3s (Lightweight Certified Kubernetes).
* **Control Plane:** Single master node managing the cluster state and API server.
* **Worker Node:** A dedicated agent node for running containerized network functions (CNFs).
* **Network CNI:** Flannel (VXLAN) for seamless L3 pod-to-pod communication.
* **Storage:** SQLite (via Kine) to minimize memory overhead on edge-optimized hardware.

---

## 2. Infrastructure & Environment
The deployment was executed using Ubuntu 22.04 LTS instances. The hardware specifications were selected to reflect a balance between control plane stability and agent efficiency.

| Component | Role | Instance Type | vCPU | RAM | Storage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **K3s-Master** | Control Plane | t3.medium | 2 | 4 GB | 20 GB |
| **K3s-Worker** | Agent Node | t3.small | 1 | 2 GB | 20 GB |

### Network Security Configuration
The AWS Security Group was configured with the following ingress rules to ensure cluster connectivity:
* **TCP 6443:** Kubernetes API Server (required for node-to-master communication).
* **UDP 8472:** Flannel VXLAN (required for the overlay network fabric).
* **TCP 10250:** Kubelet API (required for metrics and logs).

---

## 3. Implementation Evidence

### 3.1 Node Status Verification
The following command confirms that the Control Plane and the Worker node are in a **Ready** state. This indicates that the Kubelet on each node is healthy and communicating with the API server.

```bash
sudo kubectl get nodes


## 3.2 System Pods and Networking Status
The following output shows all system-level pods (CoreDNS, Metrics Server, and Traefik) running across the namespace. This confirms that the internal networking (Flannel) and Ingress (Traefik) are fully functional.
![Pods Status](img/pods_status.png)

## 3.3 AWS EC2 Management Console
This view from the AWS Console shows the two active EC2 instances (*t3.medium* for the Master and *t3.micro* for the Worker) in the running state within the us-east-1 region.
![AWS Console](img/aws_console.png)

## 3.4 Terminal Installation Output
This screenshot captures the final terminal output after running the K3s installation and join commands, showing the successful communication between the local PowerShell environment and the AWS cloud instances.
![Terminal Output](img/terminal_output.png)
