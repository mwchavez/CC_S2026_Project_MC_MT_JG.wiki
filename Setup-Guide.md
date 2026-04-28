# Setup Guide

## Overview
This guide walks through the full setup process for the CloudHoney system, from initial cloud configuration to a fully functioning pipeline. It is designed to be followed in sequence, as each component depends on the previous one being properly configured.

The system is built in layers, starting with the Google Cloud environment, followed by the honeypot deployment, logging pipeline, event processing, alerting, and finally monitoring and visualization.

---

## Step 1: Initialize Google Cloud Environment

Begin by creating a new Google Cloud project and enabling billing. This is required before any services can be provisioned.

Once the project is created, configure a custom VPC. This allows you to control how resources communicate internally and externally, rather than relying on default networking.

Next, configure IAM roles based on responsibilities:
- Create a dedicated service account for CloudHoney services
- Assign administrator permissions to the project owner
- Assign editor permissions to the user responsible for running the honeypot
- Assign viewer permissions for read-only access

After IAM is configured, enable all required APIs. These include services for compute, storage, logging, monitoring, serverless functions, Pub/Sub messaging, Firestore, and scheduling.

---

## Step 2: Build and Test the Honeypot Locally

Before deploying to the cloud, build and test the honeypot locally.

Create a Python Flask application:
- Define the main application file (`app.py`)
- Implement endpoints to simulate attack surfaces
- Log incoming requests as structured JSON data

Run the application locally to confirm:
- Endpoints respond correctly
- Logs are generated as expected
- Attack simulations behave properly

---

## Step 3: Deploy Honeypot to Compute Engine

Create a Compute Engine virtual machine to host the honeypot.

Configure firewall rules:
- Allow SSH only from trusted IPs
- Allow HTTP on port 5000 from the traffic generator source

After connecting via SSH:
- Install dependencies
- Deploy and run the Flask application
- Enable Cloud Logging integration

Configure `systemd` so the application runs automatically on startup.

Verify that honeypot activity appears in Cloud Logging.

---

## Step 4: Configure Logging and Storage

Create a Cloud Storage bucket and enable object versioning.

Create a log sink to route logs from Cloud Logging to the storage bucket and grant it write permissions.

Test by generating traffic and confirming:
- Logs appear in Cloud Logging
- Logs are eventually written to the storage bucket

---

## Step 5: Set Up Traffic Simulation

Use the `simulator.py` script to generate attack traffic.

Run the simulator and confirm:
- The honeypot receives traffic
- Logs are generated
- Data begins moving through the pipeline

---

## Step 6: Build Event Processing Pipeline

Create a Firestore database.

Set up two Pub/Sub topics:
- `cloudhoney-events` for raw logs
- `cloudhoney-alerts` for triggered alerts

Create a second log sink to route logs from Cloud Logging to Pub/Sub.

Update IAM roles to allow the Cloud Function to receive events.

Deploy the `classify_event` Cloud Function:
- Processes events from Pub/Sub
- Applies detection rules
- Stores results in Firestore
- Publishes alerts

Run the simulator and verify that events are processed and stored.

---

## Step 7: Validate End-to-End Pipeline

Run multiple simulated attack scenarios and confirm the full flow:

Simulator → Honeypot → Cloud Logging → Pub/Sub → Cloud Function → Firestore + Alerts

Check logs, function execution, and database entries to ensure everything is working.

---

## Step 8: Configure Alerting System

Store the SendGrid API key in Secret Manager and grant access to the application.

Deploy the `deliver_alert` Cloud Function to send email alerts.

Test by triggering events and confirming email delivery.

Set up Cloud Scheduler to automate execution and verify scheduled runs.

---

## Step 9: Deploy Dashboard

Use the dashboard folder:
- `app.py` for backend logic
- `Dockerfile` for containerization
- `index.html` for frontend

Deploy using Cloud Run and access the service URL.

Confirm that simulated activity appears in the dashboard.

---

## Step 10: Configure Monitoring

Create a notification channel.

Set up alert policies:
- VM uptime missing
- Cloud Function error rate threshold
- Pub/Sub backlog threshold

Create a Cloud Monitoring dashboard and test alerting behavior.

---

## Final Verification

Run the simulator and confirm:
- Traffic is captured
- Logs are routed correctly
- Events are processed and stored
- Alerts are triggered and delivered
- Dashboard reflects activity
- Monitoring detects issues

---

## Quick Start

For a faster setup, follow this condensed flow:

1. Create a GCP project, enable billing, configure VPC, and assign IAM roles  
2. Enable all required APIs (Compute Engine, Cloud Functions, Pub/Sub, Firestore, Logging, Monitoring, Cloud Run, Secret Manager)  
3. Deploy the honeypot to a Compute Engine VM and verify logs in Cloud Logging  
4. Create a Cloud Storage bucket and configure a log sink (Logging → Storage)  
5. Run the traffic simulator to generate honeypot activity  
6. Set up Firestore and Pub/Sub topics (`cloudhoney-events`, `cloudhoney-alerts`)  
7. Create a second log sink (Logging → Pub/Sub)  
8. Deploy the `classify_event` Cloud Function and verify event processing  
9. Configure Secret Manager and deploy the `deliver_alert` Cloud Function  
10. Deploy the dashboard using Cloud Run and confirm data visualization  
11. Configure monitoring alerts and test the full pipeline  

This sequence provides a minimal path to getting the full system running and validated.