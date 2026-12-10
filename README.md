# 🚀 AWS EKS – NGINX Deployment with Kubernetes LoadBalancer

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonwebservices)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-Web_Server-009639?logo=nginx)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?logo=ubuntu&logoColor=white)

## 📖 Project Overview

This hands-on DevOps project demonstrates how to provision an Amazon Elastic Kubernetes Service (EKS) cluster, deploy a containerized NGINX application, and expose it to external users through a Kubernetes LoadBalancer Service integrated with AWS Elastic Load Balancing.

The project uses an Ubuntu EC2 administration host, two EC2 worker nodes, and two NGINX pod replicas to demonstrate cloud infrastructure provisioning, container orchestration, load balancing, self-healing, and application verification.

## 📑 Table of Contents

- [Project Objectives](#-project-objectives)
- [Architecture](#-architecture)
- [Project Configuration](#-project-configuration)
- [Technologies Used](#-technologies-used)
- [Repository Structure](#-repository-structure)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Deployment Workflow](#-deployment-workflow)
- [Verification](#-verification)
- [Access the Application](#-access-the-application)
- [Screenshots](#-screenshots)
- [Troubleshooting](#-troubleshooting)
- [Cleanup](#-cleanup)
- [Learning Outcomes](#-learning-outcomes)
- [Future Enhancements](#-future-enhancements)

## 🎯 Project Objectives

- Provision an Amazon EKS cluster using eksctl.
- Configure an Ubuntu EC2 administration host with AWS CLI, kubectl, and eksctl.
- Deploy NGINX using declarative Kubernetes YAML manifests.
- Maintain two application replicas and demonstrate Kubernetes self-healing.
- Expose the application through an internet-facing AWS load balancer.
- Validate application connectivity and troubleshoot Kubernetes resources.

## 🏗️ Architecture

### Application traffic flow

```text
Users / Web Browser
        |
        v
AWS Classic Load Balancer (HTTP: 80)
        |
        v
Worker Node / NodePort
        |
        v
Kubernetes Service (nginx-service)
        |
        +-------------------+
        v                   v
   NGINX Pod 1         NGINX Pod 2
```

The Kubernetes Deployment maintains the desired replica count, while the Service selects matching pods using the `app: nginx` label. The AWS-managed EKS control plane handles scheduling and cluster management; it is not part of the application request path.

The Classic Load Balancer represents the intended lab configuration. The actual load balancer type depends on the cluster's installed controllers and configuration. HTTP is configured on port 80; HTTPS requires additional TLS configuration.

## ⚙️ Project Configuration

| Component | Configuration |
| --- | --- |
| Cloud provider | Amazon Web Services |
| AWS region | eu-north-1 (Stockholm) |
| Administration host | Ubuntu Server 24.04 LTS |
| Cluster name | `my-cluster` |
| Worker node instance type | `c7i-flex.large` |
| Worker nodes | 2 |
| Deployment | `nginx-deployment` |
| Container image | `nginx:latest` |
| Pod replicas | 2 |
| Service | `nginx-service` |
| Service type | LoadBalancer |
| Service / target port | 80 / 80 |

## 🛠️ Technologies Used

| Technology | Purpose |
| --- | --- |
| Amazon EKS | Managed Kubernetes control plane |
| Amazon EC2 | Administration host and worker nodes |
| Amazon VPC | Network infrastructure |
| Elastic Load Balancing | External application access |
| Kubernetes | Container orchestration |
| AWS CLI | AWS resource management |
| eksctl | EKS cluster provisioning |
| kubectl | Kubernetes resource management |
| NGINX | Containerized web server |
| YAML | Declarative resource configuration |
| Ubuntu | Administration host operating system |

## 📁 Repository Structure

Suggested repository layout:

```text
aws-eks-nginx-loadbalancer/
├── README.md
├── installation.md
├── ARCHITECTURE.md
├── LICENSE
├── .gitignore
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
├── diagrams/
│   └── architecture.png
└── screenshots/
    ├── 01-launch-ec2.png
    ├── 02-install-awscli.png
    ├── 03-install-kubectl.png
    ├── 04-install-eksctl.png
    ├── 05-create-cluster.png
    ├── 06-get-nodes.png
    ├── 07-get-pods.png
    ├── 08-get-service.png
    ├── 09-load-balancer.png
    └── 10-nginx-homepage.png
```

## 📋 Prerequisites

- An active AWS account with appropriate IAM permissions for EKS and related AWS resources.
- An Ubuntu EC2 administration host with internet connectivity.
- An SSH key pair and restricted SSH access.
- AWS CLI, kubectl, and eksctl (installation covered in the guide).

> **Security:** Prefer temporary AWS credentials or an appropriate IAM role. Never commit AWS access keys, private SSH keys, or sensitive kubeconfig files to GitHub.

## 🚀 Quick Start

Clone your repository (replace `<your-username>` with your GitHub username):

```bash
git clone https://github.com/<your-username>/aws-eks-nginx-loadbalancer.git
cd aws-eks-nginx-loadbalancer
```

Follow the [Installation and Deployment Guide](installation.md) to configure the administration host and create the EKS cluster.

Once the cluster is ready and the manifests are available, deploy the application:

```bash
kubectl apply -f kubernetes/deployment.yaml
kubectl apply -f kubernetes/service.yaml
```

## 🔄 Deployment Workflow

1. Launch the Ubuntu EC2 administration instance.
2. Install AWS CLI, kubectl, and eksctl.
3. Configure and verify AWS authentication.
4. Provision the EKS cluster and two worker nodes.
5. Update kubeconfig to connect to the cluster.
6. Apply the NGINX Deployment manifest.
7. Create the LoadBalancer Service.
8. Verify nodes, pods, services, and endpoints.
9. Access NGINX using the external load balancer DNS name.

## ✅ Verification

```bash
aws sts get-caller-identity
kubectl get nodes
kubectl rollout status deployment/nginx-deployment
kubectl get deployments
kubectl get pods -o wide
kubectl get svc nginx-service
kubectl describe svc nginx-service
kubectl get endpointslices -l kubernetes.io/service-name=nginx-service
```

Expected results:

- Two worker nodes in `Ready` state.
- NGINX Deployment with `2/2` ready replicas.
- Two running NGINX pods.
- LoadBalancer Service with an assigned external DNS name.
- EndpointSlices containing ready application endpoints.

## 🌐 Access the Application

Retrieve the external DNS name:

```bash
kubectl get svc nginx-service
```

Wait until the `EXTERNAL-IP` column displays a load balancer hostname rather than `<pending>`.

Open `http://<LoadBalancer-DNS>` in a browser or test using:

```bash
LB_DNS=$(kubectl get svc nginx-service -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl "http://$LB_DNS"
```

Expected result: **Welcome to nginx!**

## 📸 Screenshots

<img width="940" height="587" alt="image" src="https://github.com/user-attachments/assets/3a260f84-4b1b-4911-af4d-3d4db3f773e5" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/143f0f52-45f6-44ad-9db3-0c13f132b349" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/f9194fb6-f458-41fd-bf68-b81eba56f4a6" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/8e9da8b9-e7e0-48cc-9915-c1576772459e" />

<img width="940" height="586" alt="image" src="https://github.com/user-attachments/assets/3550c96f-a270-48c7-9073-fd668395bfa3" />


## 🔧 Troubleshooting

| Issue | Initial checks |
| --- | --- |
| LoadBalancer stuck in Pending | Service events, IAM permissions, subnet configuration |
| Application connection timeout | Listener, backend health, security groups and network ACLs |
| Pods not running | Pod events, container logs and image pull status |
| Missing service endpoints | Pod readiness and matching labels/selectors |
| AWS authentication failure | `aws sts get-caller-identity` |
| kubectl connection failure | kubeconfig, IAM access and cluster endpoint connectivity |

For detailed troubleshooting, see the troubleshooting section of the [installation guide](installation.md).

## 🧹 Cleanup

AWS resources can incur charges even when the application is idle. When the lab is complete, verify that you are connected to the correct cluster, then delete the application and cluster:

```bash
kubectl config current-context
kubectl delete -f kubernetes/service.yaml
kubectl delete -f kubernetes/deployment.yaml
```

Confirm that the associated AWS load balancer has been removed before deleting the cluster:

```bash
eksctl delete cluster --name my-cluster --region eu-north-1 --wait
```

Terminate the separately created administration EC2 instance if no longer needed. Check the AWS Console for remaining load balancers, EBS volumes, NAT gateways, Elastic IPs, and other billable resources created for the lab.

## 📚 Learning Outcomes

- AWS EKS architecture and managed Kubernetes infrastructure.
- Kubernetes Deployments, ReplicaSets, pods, and Services.
- Declarative application deployment using YAML.
- NodePort networking and AWS load balancer integration.
- Replica management, self-healing, and manual scaling.
- Application verification and infrastructure troubleshooting.
- Cloud resource lifecycle and cost management.

## 🔮 Future Enhancements

- Deploy a custom containerized web application.
- Configure AWS Application Load Balancer using Ingress.
- Store container images in Amazon ECR.
- Package Kubernetes manifests using Helm.
- Configure Horizontal Pod Autoscaler and resource requests.
- Integrate Prometheus and Grafana for monitoring.
- Automate deployments through a Jenkins or GitHub Actions CI/CD pipeline.
- Enable HTTPS using AWS Certificate Manager and a compatible load balancer.
