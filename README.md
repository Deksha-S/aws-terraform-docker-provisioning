# Internship Project Report: Industry-Oriented Infrastructure Provisioning Using IaC

**Intern Role:** DevOps & Cloud Automation Intern
**Program:** RISE 4.0 Internship Program by Tamizhan Skills
**Project Focus:** Infrastructure as Code (IaC), Cloud Automation, Containerization

---

## 📌 Executive Summary
Manual cloud infrastructure setup is highly susceptible to human error, environment inconsistencies, and slow scaling times. To address these industry challenges, this project demonstrates the automated provisioning of a secure AWS network and the deployment of a containerized application using **Terraform** and **Docker**. 

By defining the infrastructure as code, this project achieves a repeatable, version-controlled, and reliable deployment pipeline that aligns with modern DevOps best practices.

## 🎯 Project Objectives
1. **Automate Provisioning:** Eliminate manual "ClickOps" in the AWS Management Console by writing declarative configuration code.
2. **Network Security:** Architect a custom Virtual Private Cloud (VPC) with explicitly defined public subnets, internet gateways, and strict security group firewalls.
3. **Application Automation:** Integrate Docker initialization directly into the EC2 instance bootstrapping process (`user_data`) for zero-touch application deployment.
4. **Lifecycle Management:** Demonstrate the ability to rapidly deploy, update, and cleanly destroy cloud environments to optimize cloud costs.

## 🏗️ Architecture & Implementation
The project utilizes Terraform to interact with the AWS API, provisioning the following resources:
* **Custom VPC:** A private, isolated network environment (`10.0.0.0/16`).
* **Public Subnet:** Hosted in `us-east-1a` with auto-assigned public IPs for internet accessibility.
* **Routing:** An Internet Gateway and Route Table configured to route external traffic securely to the subnet.
* **Security Group:** A virtual firewall restricted to allow only inbound HTTP (Port 80) and SSH (Port 22) traffic.
* **Compute (EC2):** An automated deployment of the latest Ubuntu 22.04 LTS instance.
* **Containerization:** A shell script executed on boot that installs Docker and deploys an Nginx web server container automatically.

## 🛠️ Technology Stack
* **Cloud Provider:** Amazon Web Services (AWS)
* **IaC Tool:** HashiCorp Terraform
* **Container Engine:** Docker
* **Operating System:** Ubuntu Linux
* **Version Control:** Git

## 📈 Outcomes & Business Value
* **Eliminated Configuration Drift:** Ensured that the deployed environment exactly matches the defined code, preventing "it works on my machine" issues.
* **Rapid Disaster Recovery:** The entire infrastructure and application can be rebuilt from scratch in under 2 minutes using a single `terraform apply` command.
* **Cost Efficiency:** Automated the teardown process (`terraform destroy`) to ensure idle resources do not generate unnecessary AWS billing.

---
*This project was completed as a practical demonstration of cloud automation skills during the RISE 4.0 Internship Program.*