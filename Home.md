# CloudHoney  
### Cloud-Based Financial Honeypot & Security Event Monitoring Platform  
**Real-Time Attack Simulation, Detection, and Visualization using GCP**

---

## Overview

**CloudHoney** is a cloud-native security monitoring system designed to simulate and analyze cyberattacks targeting financial environments. The platform uses a honeypot-based approach to attract malicious activity, process events through a structured detection pipeline, and present real-time insights through a live dashboard.

Rather than focusing only on log collection, this project demonstrates a complete, end-to-end pipeline that captures, processes, and explains attack behavior in a modern cloud environment.

> **In simple terms:** CloudHoney acts like a fake financial system that attackers interact with. Every request is captured, analyzed, and turned into a security alert, allowing us to understand how attacks happen and how they would be handled in a real-world setting.

---

## Project Objectives

- Build a centralized detection pipeline capable of identifying multiple attack types  
- Design a scalable cloud architecture using GCP services  
- Simulate realistic financial-sector attack behavior  
- Implement rule-based detection for identifying suspicious activity  
- Store and manage structured event data for analysis  
- Develop a real-time dashboard that provides:
  - Live attack activity  
  - Alert classification and severity  
  - Trends across attack types  
  - Clear context behind each alert  

---

## System Architecture Overview

CloudHoney is built as a layered pipeline where each component handles a specific responsibility.

### 1. Automation & Traffic Generation  
Cloud Scheduler triggers a Python-based traffic simulator that generates realistic attack patterns on a defined schedule.

### 2. Honeypot Endpoint  
A Flask application hosted on a Compute Engine VM exposes decoy banking endpoints such as `/login`, `/transfer`, and `/payment`. All incoming requests are captured and logged.

### 3. Log Ingestion & Storage  
Event data is sent to Cloud Logging and stored in Cloud Storage for long-term retention and analysis.

### 4. Detection & Processing  
Cloud Functions process incoming events, apply detection rules, and classify activity. Results are stored in Firestore, and alerts are published through Pub/Sub.

### 5. Visualization & Alerting  
A Cloud Run dashboard displays real-time attack data, alert breakdowns, and system activity. Alerts can also be delivered via email.

---

## Detection Capabilities

CloudHoney identifies multiple categories of attack behavior based on request patterns and thresholds:

- Credential stuffing  
- Wire transfer and payment probing  
- SQL injection attempts  
- Port scanning behavior  
- Account takeover reconnaissance  

Each alert includes contextual details explaining **why it was triggered**, helping translate raw event data into actionable insight.

---

## System Workflow

The system operates as a continuous detection pipeline:

1. Attack traffic is generated automatically  
2. Requests are captured by the honeypot  
3. Events are logged and stored  
4. Detection rules are applied in real time  
5. Alerts are generated and classified  
6. Data is visualized through the dashboard  

This workflow mirrors how modern cloud-based security monitoring systems operate.

---

## Documentation Structure

This Wiki provides a structured breakdown of the system:

- **Architecture** — System design, data flow, and cloud components
- **Compliance Mapping** — Mapping of system design to financial security standards
- **GCP Services Inventory** — Services used and their roles in the architecture  
- **Implementation Log** — Development progress and system evolution   
- **Setup Guide** — Instructions for deployment and execution 

Additional technical details and supporting materials are available within the repository.

---

## Team

- **Moses** — Project Lead / Cloud Architect  
- **Marissa Turner** — Developer / Cloud Engineer  
- **Juliana Garza** — Security & Documentation Lead  

---

## Quick Start

To begin working with the system:

1. Clone the repository  
2. Configure required GCP services  
3. Deploy infrastructure components  
4. Run the traffic simulator or enable Cloud Scheduler  
5. Access the dashboard to monitor activity  

---

## Summary

CloudHoney demonstrates how cloud infrastructure, automation, and security detection techniques can be combined to simulate, detect, and visualize cyber threats in a scalable and structured way. The project reflects real-world security workflows and highlights how modern systems process and respond to attack activity in real time.
