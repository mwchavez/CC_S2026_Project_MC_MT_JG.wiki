# GCP Services Inventory

**Project:** CloudHoney  
**Platform:** Google Cloud Platform (GCP)  

---

## Overview

This page documents all **12 GCP services** used in CloudHoney, including their role within the system, service model (IaaS/PaaS), AWS equivalents, and how each service contributes to the overall pipeline.

For Platform-as-a-Service (PaaS) components, this page also explains the **underlying infrastructure (IaaS)** that Google manages behind the scenes. This highlights how managed services are built on top of foundational cloud resources and demonstrates a deeper understanding of cloud architecture.

---

## Service Inventory

| # | Service | Model | AWS Equivalent | Role in CloudHoney |
|---|---|---|---|---|
| 1 | Compute Engine | IaaS | EC2 | Hosts the honeypot application |
| 2 | VPC Network | IaaS | VPC | Network isolation and firewall control |
| 3 | Cloud Logging | PaaS | CloudWatch Logs | Centralized event ingestion |
| 4 | Cloud Storage | IaaS | S3 | Long-term log storage |
| 5 | Cloud Functions | PaaS | Lambda | Event processing and detection |
| 6 | Pub/Sub | PaaS | SNS | Messaging pipeline |
| 7 | Firestore | PaaS | DynamoDB | Real-time event database |
| 8 | Secret Manager | PaaS | Secrets Manager | Secure credential storage |
| 9 | Cloud Run | PaaS | App Runner | Dashboard hosting |
| 10 | Cloud Monitoring | PaaS | CloudWatch | Metrics and observability |
| 11 | Cloud IAM | IaaS | IAM | Identity and access control |
| 12 | Cloud Scheduler | PaaS | EventBridge Scheduler | Automation |

---

## Service Details

### Compute Engine (IaaS)
**Role:** Hosts the honeypot application  
**Usage:** Runs the Flask-based decoy banking system inside a secured VPC  

Compute Engine provides full control over the virtual machine environment, allowing the honeypot to simulate a real system that attackers can interact with. This level of control is important for replicating realistic attack scenarios.

**Free Tier:** e2-micro instance (limited hours/month)

---

### VPC Network (IaaS)
**Role:** Network isolation and security  
**Usage:** Controls inbound and outbound traffic using firewall rules  

The VPC ensures that all components operate within a controlled environment. A deny-all ingress approach is used, with only required traffic explicitly allowed, reducing the system’s exposure to unintended access.

**Free Tier:** No direct cost (usage-based)

---

### Cloud Logging (PaaS)
**Role:** Centralized log ingestion  
**Usage:** Collects and stores all honeypot-generated event data  

Cloud Logging acts as the entry point for all system activity. It ensures that every request made to the honeypot is captured in a structured format, making it easier to process and analyze downstream.

#### Underlying Infrastructure
Cloud Logging is built on:
- Compute Engine (log processing)  
- Distributed storage systems (log retention)  
- Google’s internal orchestration systems  

**Free Tier:** Limited ingestion per month

---

### Cloud Storage (IaaS)
**Role:** Long-term log storage  
**Usage:** Stores structured JSON logs for auditing and historical analysis  

Cloud Storage provides durable and scalable storage for logs that may be needed later for analysis, reporting, or compliance purposes. Data is organized in a way that supports efficient retrieval.

**Free Tier:** 5 GB storage

---

### Cloud Functions (PaaS)
**Role:** Event processing and detection  
**Usage:** Evaluates events against detection rules and classifies activity  

Cloud Functions enables event-driven processing without managing servers. Each incoming log triggers a function that applies detection logic, making the pipeline efficient and scalable.

#### Underlying Infrastructure
Cloud Functions runs on:
- Containerized environments  
- Compute Engine VMs (provisioned automatically)  
- Internal networking within GCP  

**Free Tier:** 2 million invocations/month

---

### Pub/Sub (PaaS)
**Role:** Messaging and alert pipeline  
**Usage:** Transfers event data between system components  

Pub/Sub decouples different parts of the system, allowing logs, processing, and alerting to operate independently. This improves reliability and ensures the system can handle bursts of activity.

#### Underlying Infrastructure
Pub/Sub uses:
- Distributed messaging systems  
- Compute Engine processing  
- Multi-zone replication  

**Free Tier:** Limited message throughput

---

### Firestore (PaaS)
**Role:** Real-time event database  
**Usage:** Stores classified events for dashboard visualization  

Firestore enables real-time data access, which allows the dashboard to update instantly as new events are processed. This is essential for creating a responsive monitoring experience.

#### Underlying Infrastructure
Firestore is built on:
- Distributed database systems  
- Compute Engine processing  
- Globally replicated storage  

**Free Tier:** Limited reads/writes per day

---

### Secret Manager (PaaS)
**Role:** Secure credential storage  
**Usage:** Stores API keys and sensitive configuration data  

Secret Manager ensures that sensitive data is never exposed in code. Credentials are retrieved securely at runtime, reducing the risk of leaks or misuse.

#### Underlying Infrastructure
Secret Manager uses:
- Encrypted storage systems  
- Hardware Security Modules (HSMs)  
- Compute Engine for API access  

**Free Tier:** Limited active secrets

---

### Cloud Run (PaaS)
**Role:** Dashboard hosting  
**Usage:** Runs the containerized visualization dashboard  

Cloud Run allows the dashboard to scale automatically and only consume resources when in use. This makes it cost-efficient and ideal for demonstration environments.

#### Underlying Infrastructure
Cloud Run runs on:
- Google Kubernetes Engine (GKE)  
- Compute Engine VMs  
- Load balancing infrastructure  

**Free Tier:** Limited CPU/memory usage

---

### Cloud Monitoring (PaaS)
**Role:** Metrics and observability  
**Usage:** Tracks system performance and health  

Cloud Monitoring provides visibility into how the system is performing, including function execution, log activity, and system reliability.

#### Underlying Infrastructure
Cloud Monitoring uses:
- Time-series databases  
- Compute Engine processing  
- Distributed metric storage  

**Free Tier:** Basic monitoring included

---

### Cloud IAM (IaaS)
**Role:** Identity and access control  
**Usage:** Manages permissions for users and services  

IAM ensures that access to resources is controlled and auditable. It enforces least-privilege access and separates responsibilities between users and services.

**Free Tier:** Included

---

### Cloud Scheduler (PaaS)
**Role:** Automation  
**Usage:** Triggers attack simulations on a schedule  

Cloud Scheduler ensures the system can run continuously without manual intervention. It is used to simulate consistent attack activity for testing and demonstration.

#### Underlying Infrastructure
Cloud Scheduler runs on:
- Managed scheduling systems  
- Compute Engine infrastructure  
- Persistent job queues  

**Free Tier:** Limited scheduled jobs

---

## Cost & Usage Overview

| Service | Free Tier Limit | Expected Usage |
|---|---|---|
| Compute Engine | e2-micro | Low (honeypot VM) |
| Cloud Functions | 2M invocations | Low (event-driven) |
| Pub/Sub | Limited messages | Low |
| Firestore | Limited reads/writes | Moderate |
| Cloud Storage | 5 GB | Low |
| Cloud Run | Limited CPU/memory | Low |
| Cloud Logging | Limited ingestion | Moderate |
| Cloud Monitoring | Basic metrics | Low |
| Cloud Scheduler | Limited jobs | Very low |

---

## Summary

CloudHoney combines both **IaaS and PaaS services** to build a modular and scalable security monitoring system.

- IaaS services provide control over infrastructure and networking  
- PaaS services simplify development and automate scaling  
- Together, they create a system that mirrors real-world cloud security architectures  

Understanding both the high-level services and their underlying infrastructure is essential for designing secure, efficient, and scalable cloud systems.