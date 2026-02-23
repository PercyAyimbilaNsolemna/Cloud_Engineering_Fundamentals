<div align="center">

# AWS Well-Architected & CAF Assessment

**Project:** Design and Evaluate an AWS Solution Using the Well-Architected and Cloud Adoption Frameworks

---

*A comprehensive architectural review and cloud migration strategy assessment*

</div>

---

## Table of Contents

- [Thinking Process](#thinking-process)
- [Task 1 — Review the Existing Architecture](#task-1--review-the-existing-architecture)
- [Task 2 — AWS Well-Architected Framework Evaluation](#task-2--aws-well-architected-framework-evaluation)
- [Task 3 — AWS Cloud Adoption Framework (CAF) Readiness Summary](#task-3--aws-cloud-adoption-framework-caf-readiness-summary)
- [Task 4 — Improved AWS Architecture Design](#task-4--improved-aws-architecture-design)
- [Reflection](#reflection)

---

## Thinking Process

Before designing an AWS architecture, the below structured approach is followed:

---

### 1. Understand the Application

Identify workload: a two-tier web app (frontend + backend DB).

Ask critical questions: traffic patterns, downtime tolerance, data criticality, public access.

---

### 2. Identify Failure Points

Consider all single points of failure: single web server, single DB, no backups.

Identify operational inefficiencies, security gaps, and performance risks.

---

### 3. Map Problems to Cloud Advantages

Leverage AWS services to solve each risk: Auto Scaling, Multi-AZ, managed DBs, monitoring.

---

### 4. Design in Layers

<table>
<tr>
<td width="20%"><strong>Edge Layer</strong></td>
<td width="80%">DNS, HTTPS</td>
</tr>
<tr>
<td><strong>Traffic Layer</strong></td>
<td>Load Balancer</td>
</tr>
<tr>
<td><strong>Compute Layer</strong></td>
<td>Web/App Servers</td>
</tr>
<tr>
<td><strong>Data Layer</strong></td>
<td>Managed DB</td>
</tr>
<tr>
<td><strong>Operations Layer</strong></td>
<td>Monitoring, Logging, Automation</td>
</tr>
</table>

---

### 5. Align Architecture with WAF Pillars

Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization.

---

### 6. Choose AWS Services Last

Only after defining business and technical requirements.

<div align="center">

**This ensures architecture decisions are risk-driven and outcome-oriented, not just service-based.**

</div>

---

## Task 1 – Review the Existing Architecture

**Assumptions:**

- Early-stage, small-to-medium organization with on-premises servers.
- Two-tier web app: single web server + single database server.

---

### Existing Architecture Summary

```
Internet Users
     │
     ▼
Company Firewall
     │
     ▼
Web/Application Server (Single VM)
     │
     ▼
Database Server (Single VM)
     │
     ▼
Local Storage / Backup
```

---

### Components of the Workload

<table>
<tr>
<th width="20%">Layer</th>
<th width="30%">Component</th>
<th width="50%">Purpose</th>
</tr>
<tr>
<td><strong>Client Layer</strong></td>
<td>Web browsers / mobile users</td>
<td>Access application</td>
</tr>
<tr>
<td><strong>Network Layer</strong></td>
<td>Firewall + public IP</td>
<td>Controls incoming traffic</td>
</tr>
<tr>
<td><strong>Application Layer</strong></td>
<td>Web/App Server</td>
<td>Runs frontend + backend logic</td>
</tr>
<tr>
<td><strong>Data Layer</strong></td>
<td>Database Server</td>
<td>Stores application data</td>
</tr>
<tr>
<td><strong>Storage</strong></td>
<td>Local disk storage</td>
<td>Holds files and DB backups</td>
</tr>
<tr>
<td><strong>Operations</strong></td>
<td>Manual administration</td>
<td>Updates, monitoring, deployments</td>
</tr>
</table>

---

### Identified Risks

<table>
<tr>
<th width="20%">Category</th>
<th width="40%">Observation</th>
<th width="40%">Risk</th>
</tr>
<tr>
<td><strong>Availability</strong></td>
<td>Single web server</td>
<td>Downtime if server fails</td>
</tr>
<tr>
<td><strong>Reliability</strong></td>
<td>Single database</td>
<td>Data unavailable during failure</td>
</tr>
<tr>
<td><strong>Backup</strong></td>
<td>Manual backups</td>
<td>Potential data loss</td>
</tr>
<tr>
<td><strong>Security</strong></td>
<td>Broad firewall exposure</td>
<td>Increased attack surface</td>
</tr>
<tr>
<td><strong>Performance</strong></td>
<td>No scaling capability</td>
<td>Poor performance under load</td>
</tr>
<tr>
<td><strong>Operations</strong></td>
<td>Manual management</td>
<td>Human error and slow recovery</td>
</tr>
</table>

---

## Task 2 – AWS Well-Architected Framework Evaluation

<table>
<tr>
<th width="20%">Pillar</th>
<th width="25%">Observation</th>
<th width="30%">Improvement Recommendation</th>
<th width="25%">Supporting AWS Service</th>
</tr>
<tr>
<td><strong>Operational Excellence</strong></td>
<td>System administration and deployments are manual.</td>
<td>Introduce automated deployments, centralized logging, and IaC.</td>
<td>AWS CloudWatch, AWS CloudFormation, AWS CodePipeline</td>
</tr>
<tr>
<td><strong>Security</strong></td>
<td>Application and database share open network access with minimal control.</td>
<td>Implement least-privilege access, private networking, and encryption.</td>
<td>AWS IAM, Amazon VPC, Security Groups, KMS</td>
</tr>
<tr>
<td><strong>Reliability</strong></td>
<td>Single web server and DB create single points of failure.</td>
<td>Deploy across multiple AZs with automated failover and backups.</td>
<td>ALB, Auto Scaling, Amazon RDS Multi-AZ</td>
</tr>
<tr>
<td><strong>Performance Efficiency</strong></td>
<td>Fixed infrastructure cannot adapt to spikes.</td>
<td>Enable auto scaling and use managed DBs optimized for workload demand.</td>
<td>EC2 Auto Scaling, Amazon RDS, Amazon CloudFront</td>
</tr>
<tr>
<td><strong>Cost Optimization</strong></td>
<td>On-prem servers run continuously regardless of utilization.</td>
<td>Use elastic resources and right-sizing to pay only for actual usage.</td>
<td>AWS Cost Explorer, Auto Scaling, AWS Compute Optimizer</td>
</tr>
</table>

---

## Task 3 – AWS Cloud Adoption Framework (CAF) Readiness Summary

**Assumption:** Organization is at **early cloud adoption stage**.

---

### Business Perspective

The organization currently operates primarily on on-premises infrastructure, with limited cloud awareness. Strategic decision-making focuses on continuity rather than cloud innovation. To succeed, leadership must define clear cloud adoption goals aligned with business outcomes, establish a cloud strategy roadmap, and integrate metrics for tracking migration benefits. Executive sponsorship ensures buy-in, resource allocation, and accountability. This approach aligns technology decisions with measurable business value.

---

### People Perspective

Workforce lacks cloud experience. Engineers are familiar with manual deployments and local networking. Training programs and a cloud center of excellence are needed to build skills in AWS core services, security, IaC, and monitoring. Redefining roles to reflect cloud responsibilities ensures reduced operational errors, faster adoption, and a sustainable cloud-first culture.

---

### Governance Perspective

Minimal formal governance exists for IT operations, increasing risk of inconsistent configurations and uncontrolled spending. Governance structures must include policies for access control, resource provisioning, budget oversight, and compliance tracking. AWS Organizations, tagging, Config, and Budgets provide the foundation for accountable, secure cloud operations.

---

### Platform Perspective

The monolithic on-prem platform limits portability, scalability, and resilience. Migrating workloads to managed services like RDS, EC2/ECS, CloudFront, and S3 enhances reliability and operational efficiency. Infrastructure as Code ensures reproducible environments and simplified scaling.

---

### Security Perspective

Current security is perimeter-focused with limited encryption and identity management. AWS security best practices including IAM roles, VPC segmentation, Security Groups, and KMS encryption mitigate risks. Continuous monitoring with GuardDuty and CloudTrail ensures compliance and threat detection.

---

### Operations Perspective

Operations are reactive and manual. Automating monitoring, logging, alerting, and incident response improves availability and recovery time. AWS CloudWatch, CloudTrail, Config, and Systems Manager enable proactive, scalable operations aligned with best practices.

---

## Task 4 – Improved AWS Architecture Design

### Architecture Goals

<table>
<tr>
<td width="50%">

- Eliminate single points of failure
- Enhance security and compliance
- Enable scaling and performance efficiency

</td>
<td width="50%">

- Improve operational observability
- Optimize costs

</td>
</tr>
</table>

---

### Architecture Layout (Textual for Draw.io)

![AWS Architecture](/architecture_diagram.drawio.png)

### WAF Pillar Alignment

<table>
<tr>
<th width="30%">Pillar</th>
<th width="70%">How Addressed</th>
</tr>
<tr>
<td><strong>Operational Excellence</strong></td>
<td>IaC, CloudFormation, CodePipeline, CloudWatch</td>
</tr>
<tr>
<td><strong>Security</strong></td>
<td>VPC private subnets, IAM, Security Groups, encryption</td>
</tr>
<tr>
<td><strong>Reliability</strong></td>
<td>Multi-AZ EC2 & RDS, ALB failover, automated backups</td>
</tr>
<tr>
<td><strong>Performance Efficiency</strong></td>
<td>Auto Scaling, CloudFront, RDS scaling</td>
</tr>
<tr>
<td><strong>Cost Optimization</strong></td>
<td>Auto Scaling, S3, right-sized instances, Cost Explorer</td>
</tr>
</table>

---

### CAF Alignment

<table>
<tr>
<th width="30%">CAF Perspective</th>
<th width="70%">How Addressed</th>
</tr>
<tr>
<td><strong>Business</strong></td>
<td>Cloud strategy supports availability, cost, agility</td>
</tr>
<tr>
<td><strong>People</strong></td>
<td>DevOps teams trained for cloud operations</td>
</tr>
<tr>
<td><strong>Governance</strong></td>
<td>IAM, tagging, budgets, Config rules</td>
</tr>
<tr>
<td><strong>Platform</strong></td>
<td>Managed AWS services for modernized platform</td>
</tr>
<tr>
<td><strong>Security</strong></td>
<td>Private networking, encryption, IAM, monitoring</td>
</tr>
<tr>
<td><strong>Operations</strong></td>
<td>CloudWatch, CloudTrail, SSM for automation & observability</td>
</tr>
</table>

---

## Reflection

This lab reinforced the importance of **risk-driven cloud architecture design**. Beginning with a structured thinking process, I learned to assess not only technical components but also organizational readiness using the AWS CAF. Evaluating the current on-premises setup revealed single points of failure, manual operations, and security gaps. Applying the Well-Architected Framework allowed me to map each risk to a pillar and propose targeted AWS services, ensuring resilience, security, scalability, and cost efficiency. Designing the improved architecture required integrating multi-AZ deployments, auto scaling, managed databases, monitoring, and secure networking while considering CAF insights like workforce training and governance policies. Overall, this exercise emphasized the holistic approach senior architects take: balancing **technology, business outcomes, and people readiness** to ensure successful cloud adoption. The experience strengthened my ability to **communicate architecture decisions** professionally and to design solutions aligned with AWS best practices.

---

<div align="center">

*AWS Well-Architected & CAF Assessment*

**Cloud Architecture • Risk Management • Framework Alignment • Best Practices**

</div>