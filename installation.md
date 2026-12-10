# AWS EKS — NGINX Deployment Guide

This guide documents the setup of an Amazon EKS cluster in Stockholm (`eu-north-1`), deployment of a two-replica NGINX workload, and public HTTP access through a Kubernetes LoadBalancer Service. It covers environment preparation, deployment, validation, troubleshooting, and cleanup.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Test Environment](#test-environment)
- [Step 1 - Launch Ubuntu EC2 Instance](#step-1---launch-ubuntu-ec2-instance)
- [Step 2 - Connect to the EC2 Instance](#step-2---connect-to-the-ec2-instance)
- [Step 3 - Update Ubuntu Packages](#step-3---update-ubuntu-packages)
- [Step 4 - Install AWS CLI](#step-4---install-aws-cli)
- [Step 5 - Configure AWS CLI](#step-5---configure-aws-cli)
- [Step 6 - Install kubectl](#step-6---install-kubectl)
- [Step 7 - Install eksctl](#step-7---install-eksctl)
- [Step 8 - Verify Installed Tools](#step-8---verify-installed-tools)
- [Step 9 - Create the Amazon EKS Cluster](#step-9---create-the-amazon-eks-cluster)
- [Step 10 - Configure kubectl](#step-10---configure-kubectl)
- [Step 11 - Verify the Cluster](#step-11---verify-the-cluster)
- [Step 12 - Create the Kubernetes Deployment](#step-12---create-the-kubernetes-deployment)
- [Step 13 - Verify the Deployment](#step-13---verify-the-deployment)
- [Step 14 - Create the Kubernetes Service](#step-14---create-the-kubernetes-service)
- [Step 15 - Verify the Service](#step-15---verify-the-service)
- [Step 16 - Verify Endpoints](#step-16---verify-endpoints)
- [Step 17 - Test the Application](#step-17---test-the-application)
- [Step 18 - Verify Resources](#step-18---verify-resources)
- [Step 19 - Troubleshooting](#step-19---troubleshooting)
- [Step 20 - Cleanup](#step-20---cleanup)
- [Installation Complete](#installation-complete)

---

## Prerequisites

Before starting this project, make sure you have the following:

* AWS Account
* Authorized AWS identity with permissions for EKS and supporting EC2, IAM, CloudFormation and networking resources
* AWS credentials (prefer temporary credentials or an appropriately scoped EC2 IAM role)
* EC2 Key Pair
* Internet Connection

---

## Test Environment

The following configuration is used for this project guide.

| Component        | Value                   |
| ---------------- | ----------------------- |
| Operating System | Ubuntu Server 24.04 LTS |
| Cloud Provider   | AWS                     |
| Region           | eu-north-1              |
| Cluster Name     | my-cluster              |
| Worker Node Type | c7i-flex.large          |
| Worker Nodes | 2 |
| NGINX Replicas | 2 |

---

## Step 1 - Launch Ubuntu EC2 Instance

Sign in to the AWS Management Console and select Europe (Stockholm) — `eu-north-1`.

Navigate to:

```
EC2 → Launch Instance
```

Configure the instance as follows.

| Setting        | Value                   |
| -------------- | ----------------------- |
| AMI            | Ubuntu Server 24.04 LTS |
| Instance Type  | c7i-flex.large          |
| Storage        | 20 GB                   |
| Key Pair       | Your existing key pair  |
| Security Group | Create new              |

---

### Security Group Rules

Allow the following inbound rule.

| Type | Port | Source |
| ---- | ---- | ------ |
| SSH  | 22   | My IP  |

Click **Launch Instance**.

Wait until the instance state changes to **Running**.

---

## Step 2 - Connect to the EC2 Instance

Open your terminal.

Connect using SSH.

```bash
ssh -i your-key.pem ubuntu@<EC2-Public-IP>
```

Example

```bash
ssh -i mykey.pem ubuntu@13.xxx.xxx.xxx
```

If the connection is successful, you will be logged in to the Ubuntu server.

---

## Step 3 - Update Ubuntu Packages

Update the package index.

```bash
sudo apt update
```

Upgrade installed packages.

```bash
sudo apt upgrade -y
```

Updating packages prepares the host for the installation steps below.

---

## Step 4 - Install AWS CLI

AWS CLI is used to communicate with AWS services such as Amazon EKS.

Install unzip.

```bash
sudo apt install -y unzip curl
```

Download AWS CLI.

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

Extract the installer.

```bash
unzip awscliv2.zip
```

Install AWS CLI.

```bash
sudo ./aws/install
```

Verify installation.

```bash
aws --version
```

Expected output

```text
aws-cli/2.x.x
```

---

## Step 5 - Configure AWS CLI

If an EC2 IAM role is attached, skip entering static credentials and verify the identity below. Otherwise, for a lab using IAM access keys, run:

```bash
aws configure
```

Provide the following details.

```
AWS Access Key ID

AWS Secret Access Key

Default Region
```

Use

```
eu-north-1
```

Output format

```
json
```

Never commit access keys, secret keys, PEM files or AWS credential files to GitHub. Do not use root account credentials.

Verify configuration.

```bash
aws sts get-caller-identity
```

If successful, your AWS Account ID and IAM User ARN will be displayed.

---

## Step 6 - Install kubectl

kubectl is the Kubernetes command-line tool used to manage the EKS cluster.

Download kubectl for the x86-64 administration host. Ensure the client is within one minor version of the EKS control plane; select a compatible version from the Kubernetes releases if needed.

```bash
KUBECTL_VERSION=$(curl -fsSL https://dl.k8s.io/release/stable.txt)
curl -fLO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
curl -fLO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```

Make it executable.

```bash
chmod +x ./kubectl
```

Move it to the system path.

```bash
sudo mv ./kubectl /usr/local/bin
```

Verify installation.

```bash
kubectl version --client
```

Expected output

```
Client Version: v1.xx.x
```

---

## Step 7 - Install eksctl

eksctl is the official command-line utility used to create Amazon EKS clusters.

Download eksctl.

```bash
curl --silent --location "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
```

Move it to the system path.

```bash
sudo mv /tmp/eksctl /usr/local/bin
```

Verify installation.

```bash
eksctl version
```

Expected output

```
0.xxx.x
```

---

## Step 8 - Verify Installed Tools

Verify AWS CLI.

```bash
aws --version
```

Verify kubectl.

```bash
kubectl version --client
```

Verify eksctl.

```bash
eksctl version
```

All three commands should execute without errors.

---

## Step 9 - Create the Amazon EKS Cluster

Run the following command.

```bash
eksctl create cluster --name my-cluster --region eu-north-1 --node-type c7i-flex.large --nodes 2 --zones eu-north-1a,eu-north-1b
```

This command will:

* Create the Amazon EKS control plane
* Create the worker nodes
* Configure networking
* Create the required IAM roles
* Configure VPC resources

Cluster creation may take 15–20 minutes or longer. This command uses eksctl networking defaults; it does not enforce private worker subnets or the VPC CIDR shown in the architecture diagram. Confirm actual subnet and VPC settings in AWS before documenting them as deployed.

Do not interrupt the process.

---

## Step 10 - Configure kubectl

Once the cluster is created, update the local kubeconfig.

```bash
aws eks update-kubeconfig \
--region eu-north-1 \
--name my-cluster
```

This command allows kubectl to communicate with your Amazon EKS cluster.

---

## Step 11 - Verify the Cluster

Verify the worker nodes.

```bash
kubectl get nodes
```

Expected output

```text
NAME                                           STATUS   ROLES    AGE
ip-192-168-xx-xx.eu-north-1.compute.internal   Ready    <none>   xxm
ip-192-168-xx-xx.eu-north-1.compute.internal   Ready    <none>   xxm
```

If both nodes display the **Ready** status, the cluster has been created successfully.

---

## Step 12 - Create the Kubernetes Deployment

The Deployment is responsible for creating and managing the NGINX Pods. Kubernetes ensures the desired number of replicas are always running.

Create a file named **deployment.yaml**.

```bash
nano deployment.yaml
```

Paste the following YAML.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
      - name: nginx
        image: nginx:latest

        ports:
        - containerPort: 80
```

Save the file.

Apply the Deployment.

```bash
kubectl apply -f deployment.yaml
```

Expected output

```text
deployment.apps/nginx-deployment created
```

---

## Step 13 - Verify the Deployment

Check the Deployment.

```bash
kubectl get deployments
kubectl rollout status deployment/nginx-deployment
```

Expected output

```text
NAME               READY   UP-TO-DATE   AVAILABLE
nginx-deployment   2/2     2            2
```

Check the Pods.

```bash
kubectl get pods
```

Expected output

```text
NAME                                READY   STATUS    RESTARTS
nginx-deployment-xxxxxxxxxx-xxxxx   1/1     Running   0
nginx-deployment-xxxxxxxxxx-yyyyy   1/1     Running   0
```

View detailed information.

```bash
kubectl describe deployment nginx-deployment
```

---

## Step 14 - Create the Kubernetes Service

A LoadBalancer Service selects pods using `app: nginx` and requests an AWS load balancer. The actual load balancer type depends on the cluster configuration and installed controllers; verify it in the EC2 console. This manifest exposes HTTP only.

Create a file named **service.yaml**.

```bash
nano service.yaml
```

Paste the following YAML.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  selector:
    app: nginx

  ports:
  - port: 80
    targetPort: 80

  type: LoadBalancer
```

Save the file.

Deploy the Service.

```bash
kubectl apply -f service.yaml
```

Expected output

```text
service/nginx-service created
```

---

## Step 15 - Verify the Service

Check the Service.

```bash
kubectl get svc
```

Example Output

```text
NAME            TYPE           CLUSTER-IP      EXTERNAL-IP                                         PORT(S)
kubernetes      ClusterIP      10.100.0.1      <none>                                              443/TCP
nginx-service   LoadBalancer   10.100.100.235  xxxxxxxxxxxxxxxxx.eu-north-1.elb.amazonaws.com      80:30882/TCP
```

Wait a few minutes until the **EXTERNAL-IP** (AWS ELB DNS name) is assigned.

---

## Step 16 - Verify Endpoints

Ensure the Service has discovered the Pods.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=nginx-service
```

Expected output

```text
NAME                  ADDRESSTYPE   PORTS   ENDPOINTS
nginx-service-xxxxx   IPv4          80      192.168.xx.xx,192.168.xx.xx
```

If the ENDPOINTS column is empty, verify that:

* The Pods are running.
* The labels in the Deployment match the Service selector.

---

## Step 17 - Test the Application

Retrieve the LoadBalancer DNS name.

```bash
kubectl get svc
```

Example

```text
xxxxxxxxxxxxxxxxx.eu-north-1.elb.amazonaws.com
```

Open the DNS name in your web browser.

```text
http://xxxxxxxxxxxxxxxxx.eu-north-1.elb.amazonaws.com
```

Expected Result

```text
Welcome to nginx!
```

The NGINX welcome page confirms that the application is reachable through the public load balancer.

---

## Step 18 - Verify Resources

Check all Kubernetes resources.

View Nodes

```bash
kubectl get nodes
```

View Deployments

```bash
kubectl get deployments
```

View Pods

```bash
kubectl get pods
```

View Services

```bash
kubectl get svc
```

View Endpoints

```bash
kubectl get endpointslices
```

Describe the Service

```bash
kubectl describe svc nginx-service
```

Describe the Deployment

```bash
kubectl describe deployment nginx-deployment
```

View Pod logs

```bash
kubectl logs <pod-name>
```

---

## Step 19 - Troubleshooting

### LoadBalancer remains in Pending

Possible causes

* AWS is still provisioning the LoadBalancer.
* Worker nodes are not Ready.
* Insufficient IAM permissions.

Check

```bash
kubectl get svc
```

---

### Browser shows ERR_TIMED_OUT

Verify the Service.

```bash
kubectl get svc
```

Verify the Endpoints.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=nginx-service
```

Verify the Pods.

```bash
kubectl get pods
```

Test the Service locally from the administration host using port forwarding. In one terminal run:

```bash
kubectl port-forward service/nginx-service 8080:80
```

In another terminal run:

```bash
curl http://localhost:8080
```

This isolates application connectivity from external load balancer connectivity. Check Service events with `kubectl describe svc nginx-service` and inspect load balancer health checks and security groups.

Check the AWS Load Balancer status in the AWS Console.

---

### Pods are not Running

Describe the Pod.

```bash
kubectl describe pod <pod-name>
```

View logs.

```bash
kubectl logs <pod-name>
```

---

### Service has no Endpoints

Ensure the labels match.

Deployment

```yaml
labels:
  app: nginx
```

Service Selector

```yaml
selector:
  app: nginx
```

The labels must match exactly.

---

## Step 20 - Cleanup

Delete the Service.

```bash
kubectl delete -f service.yaml
```

Delete the Deployment.

```bash
kubectl delete -f deployment.yaml
```

Confirm the load balancer has been removed in the EC2 console before deleting the cluster.

Delete the EKS Cluster.

```bash
eksctl delete cluster \
--name my-cluster \
--region eu-north-1 \
--wait
```

Cluster deletion removes eksctl-managed resources where possible. Separately terminate the administration EC2 instance when no longer needed, and check for leftover load balancers, EBS volumes, NAT gateways and other billable resources.

---

## Installation Complete

After successful verification, the following milestones should be complete:

* Installed AWS CLI
* Installed kubectl
* Installed eksctl
* Configured AWS credentials
* Created an Amazon EKS cluster
* Connected kubectl to the cluster
* Deployed an NGINX application
* Exposed the application using a Kubernetes LoadBalancer Service
* Verified the deployment
* Accessed the application through the provisioned AWS load balancer

If cleanup has been performed, the cluster is no longer running.

## References

- [Amazon EKS documentation](https://docs.aws.amazon.com/eks/)
- [eksctl documentation](https://eksctl.io/)
- [Kubernetes documentation](https://kubernetes.io/docs/)