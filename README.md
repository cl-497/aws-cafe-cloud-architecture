# aws-cafe-cloud-architecture
Multi-tier AWS Cloud Architecture and Disaster Recovery Plan for a small business
**Project:** F&M Café & Bakery Cloud Adoption  
**Role:** Cloud Solutions Architect (Consultant)  
**Company:** Gelos Enterprise (Simulated Project)

## Executive Summary

F&M Café, a growing local bakery, operated entirely on manual, on-premises processes using a legacy POS system and local CSV spreadsheets. They faced significant risks regarding data loss, lacked an online ordering presence, and had no formal disaster recovery strategy.

As the lead Cloud Consultant at Gelos Enterprise, I designed a highly available, secure, and cost-optimised multi-tier cloud architecture on AWS. The solution enables online ordering, automates data backups, and implements a robust Disaster Recovery Plan (DRP) to ensure business continuity against application failures, Availability Zone outages, and cyber attacks.

## The Business Challenge

**Outdated Infrastructure**
Business functions (sales, inventory, payroll) relied on a single local computer and an external hard drive, creating a single point of failure.

**No Online Presence**
The café needed a dynamic website to allow customers to order online for pickup.

**Security & Isolation**
The new web servers and customer database had to be strictly isolated from the public internet.

**Strict Recovery Objectives**
The business required a Recovery Time Objective (RTO) of 1–2 hours for the website and a Recovery Point Objective (RPO) of ≤1 hour for website data, and ≤24 hours for daily CSV backups.

**Budget Constraints**
As a small business, the solution had to remain cost-effective and utilise pay-as-you-go pricing.

## Proposed AWS Architecture
<img width="922" height="672" alt="AWS Cloud Infrustructure" src="https://github.com/user-attachments/assets/d4be21d6-fdb6-4506-81c0-a3e02b73e207" />

To meet the client's requirements, I designed a resilient, multi-tier architecture:

- **Network Tier:** A custom Virtual Private Cloud (VPC) spanning two Availability Zones (AZs). Public subnets host the Application Load Balancer, while private subnets host the EC2 web servers and RDS database, preventing direct public access.
- **Compute Tier:** Ubuntu/Apache web servers hosted on Amazon EC2, managed by an Auto Scaling Group to handle fluctuating traffic and performing health checks to replace unhealthy instances.
- **Database Tier:** Amazon RDS for MariaDB configured for Multi-AZ deployment to ensure high availability and automatic failover.
- **Storage:** Amazon S3 for hosting static website assets, storing application logs, and archiving daily business backups (CSV/PDFs) using lifecycle policies to reduce costs.
- **Security:** AWS WAF filters malicious traffic at the edge. AWS Secrets Manager securely stores and rotates database credentials, preventing hard-coded passwords. IAM and Security Groups enforce least-privilege access.

## Disaster Recovery Plan (DRP)

I developed a comprehensive DRP to address three specific catastrophic events:

1. **Application Failure (AMI Corruption):** If a bad update corrupts the web servers, the Auto Scaling Group will pause, and the infrastructure will roll back to the last known good Amazon Machine Image (AMI). _(RTO: < 1 hour)._
2. **Availability Zone (AZ) Failure:** Because the architecture spans multiple AZs, the Application Load Balancer automatically routes traffic to the healthy AZ, and RDS automatically fails over its standby replica. _(RTO: 1–2 hours)._
3. **Cyber Attack (DDoS/Malware):** AWS WAF absorbs DDoS attacks. If malware compromises a server, Secrets Manager rotates database credentials immediately, and clean instances are launched from a secure AMI, restoring data from S3 snapshots. _(RTO: 1–2 hours)._

The architecture utilises **AWS Backup** to centralise and automate EBS snapshots, RDS point-in-time recovery (PITR), and S3 backups, ensuring that the Operations Manager can easily monitor compliance with a single dashboard.

Cross-Region Backup and Restore ensures that a regional outage will trigger an automated deployment of all services to another region using a template.

## Key Business Outcomes & Value Delivered

- **High Availability:** Achieved zero single points of failure through Multi-AZ design and load balancing.
- **Enhanced Security:** Isolated the backend via private subnets, MFA, and WAF, protecting sensitive customer and financial data.
- **Cost Optimisation:** Utilised Auto Scaling to scale down during off-peak hours, S3 lifecycle rules to move old data to cheaper tiers (Glacier), and pay-as-you-go pricing.
- **Business Continuity:** Delivered a tested DRP that meets strict RTO/RPO requirements, ensuring the café can keep taking online orders even during an outage.

## Technologies Used

- **Networking:** Amazon VPC, Subnets, Internet Gateway, NAT Gateway.
- **Compute:** Amazon EC2, Application Load Balancer (ALB), Auto Scaling Groups.
- **Storage & Database:** Amazon RDS (MariaDB), Amazon S3, Amazon EBS.
- **Security:** AWS WAF, AWS Secrets Manager, AWS IAM.
- **Management & Monitoring:** Amazon CloudWatch, AWS CloudTrail, AWS CloudFormation.
- **Backup:** AWS Backup.

## Key Takeaways

This project strengthened my ability to translate business requirements into technical cloud solutions. I gained hands-on experience designing secure VPCs, implementing self-healing architectures, and writing comprehensive Disaster Recovery Plans. It reinforced that successful cloud architecture is not just about deploying services, but about understanding cost constraints, security risks, and business continuity.

_Note: This project was completed as part of the AWS Academy Cloud Architecting curriculum._
