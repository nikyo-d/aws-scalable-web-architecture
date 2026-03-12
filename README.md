# AWS Scalable Web Application Architecture

This project demonstrates the design and deployment of a scalable cloud-based web application architecture on AWS.

The system was implemented using multiple AWS services including EC2, Auto Scaling, Elastic Beanstalk, Application Load Balancer, RDS MySQL (Multi-AZ), and SNS for notifications.

The architecture ensures scalability, high availability, and automated deployment.

---

## Architecture Overview

![Architecture](architecture.png)

The system architecture includes:

- **VPC with custom public subnets across multiple Availability Zones**
- **Internet Gateway** for public access
- **Application Load Balancer (ALB)** to distribute incoming HTTP traffic
- **Auto Scaling Group** to dynamically scale EC2 instances
- **EC2 instances with custom AMI (LAMP stack)**
- **Elastic Beanstalk** for application deployment and management
- **Amazon RDS MySQL (Multi-AZ)** for highly available database storage
- **Amazon SNS** for system health email notifications

---

## AWS Services Used

| Category | Service |
|--------|--------|
| Compute | EC2, Auto Scaling, Elastic Beanstalk |
| Database | Amazon RDS MySQL (Multi-AZ) |
| Networking | VPC, Subnets, Internet Gateway, Application Load Balancer |
| Security | Security Groups, SSH Key Pair |
| Monitoring | CloudWatch |
| Notification | Amazon SNS |

---

## Key Features

### High Availability

The application is deployed across multiple Availability Zones with an Auto Scaling Group maintaining **2–8 EC2 instances**.

![Auto Scaling](autoscaling-group.png)

Scaling rules:

- Scale out when CPU/network usage exceeds **60%**
- Scale in when usage drops below **30%**

---

### Load Balancing

Incoming traffic is distributed through an **Application Load Balancer**, ensuring efficient request handling and health monitoring.

---

### Database Redundancy

Amazon RDS MySQL is deployed with **Multi-AZ configuration** to provide automatic failover and data redundancy.

![RDS Multi AZ](rds-multiaz.png)

---

### Security Configuration

Security groups restrict access to:

- **HTTP (Port 80)** for public web access
- **SSH (Port 22)** for administrative access

![Security Group](inbound-rules.png)

---

### Monitoring and Notification

Amazon SNS is configured to send **email notifications** when the system health status changes.

![SNS Notification](SNS.png)

Example notification email:

![Email Alert](Email-Notification.png)

---

## Network Configuration

Custom VPC and subnet configuration:

![VPC Resource Map](vpc-resource-map.png)

---

## Deployment

The application was deployed using **AWS Elastic Beanstalk**, which automates environment provisioning, scaling, and monitoring.

![Elastic Beanstalk](beanstalk-health.png)

---

## Skills Demonstrated

- AWS Cloud Architecture Design
- High Availability Infrastructure
- Auto Scaling Configuration
- Load Balancing
- Cloud Networking (VPC / Subnet / IGW)
- Infrastructure Security (Security Groups)
- Cloud Monitoring and Alerts
- Application Deployment with Elastic Beanstalk

---

## Author

Meiling Dong  
Master of Information Technology  
University of Technology Sydney