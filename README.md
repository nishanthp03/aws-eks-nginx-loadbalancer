This DevOps project focuses on deploying and managing a containerized NGINX web application on Amazon Elastic Kubernetes Service (AWS EKS) using Kubernetes orchestration and AWS cloud infrastructure.

The project involves configuring an Amazon EKS cluster within a Virtual Private Cloud (VPC) and provisioning two EC2 worker nodes to run containerized workloads. An Ubuntu-based EC2 instance serves as an administration host, equipped with AWS CLI, kubectl, and eksctl to provision, configure, and manage the Kubernetes cluster.

The NGINX application is deployed using a Kubernetes Deployment with two pod replicas to improve application availability and provide self-healing capabilities. A Kubernetes Service of type LoadBalancer exposes the application to external users through an internet-facing AWS Classic Load Balancer, distributing incoming HTTP traffic to healthy application pods.

The AWS-managed EKS control plane handles cluster orchestration, scheduling, and resource management. This project demonstrates practical implementation of cloud infrastructure provisioning, container orchestration, application deployment, load balancing, replica management, and Kubernetes networking using AWS and DevOps tools.
