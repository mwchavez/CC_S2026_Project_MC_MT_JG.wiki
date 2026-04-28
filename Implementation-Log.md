# Implementation Log

## Overview
This page documents the full implementation process of the CloudHoney project, outlining how each component was built, configured, and integrated. It follows the progression of the system from initial cloud setup to a fully functioning pipeline capable of capturing, processing, and responding to simulated attack activity.

The system was developed incrementally, with each aspect building directly on the previous one to ensure stability, visibility, and proper validation at every stage.

---

## GCP Environment Setup
The first step was establishing the foundational Google Cloud environment that all other components depend on.

A new GCP project was created and billing was configured to enable service usage. A custom VPC was then created to control network behavior and isolate resources.

IAM roles were carefully assigned based on responsibilities:
- A dedicated service account was created for CloudHoney application services
- Moses was assigned administrator permissions for full project control
- Mari was assigned editor permissions to run and manage the honeypot
- Juliana was assigned viewer permissions for documentation and visibility purposes

A large set of required cloud services and APIs were enabled, grouped by function:
- Core services, IAM, and identity management
- Compute and serverless (Compute Engine, Cloud Functions, Cloud Run)
- Storage and repositories (Cloud Storage, Artifact Registry)
- Databases (Firestore)
- Messaging and scheduling (Pub/Sub, Cloud Scheduler)
- Monitoring and logging (Cloud Logging, Monitoring, Trace)

This setup ensured that all dependencies were available before moving into deployment phases.

---

## Honeypot Development (Local)
This phase focused on building and testing the honeypot before deploying it to the cloud.

A Python Flask application was created:
- `app.py` serves as the main application
- Multiple endpoints were implemented to simulate different attack surfaces
- The application logs incoming activity as structured JSON data

Templates were created to represent different attack scenarios, allowing the honeypot to simulate realistic interactions.

Local testing was performed to confirm:
- Endpoints respond correctly
- Logging captures relevant request data
- Attack simulation behavior works as expected

The honeypot code can be found in the repository under the honeypot folder.

---

## Compute Engine Deployment
A Compute Engine VM was created to host the honeypot.

Firewall rules were refined to control access:
- SSH access restricted to team IPs
- HTTP traffic allowed on port 5000 from the traffic generator source

After connecting via SSH:
- Required dependencies were installed
- The Flask honeypot was deployed and configured to run on the VM
- Google Cloud Logging integration was enabled

To ensure persistence, `systemd` was configured so the application runs automatically on startup.

Cloud Logging was verified to confirm that honeypot activity was being captured successfully.

---

## Logging & Storage Pipeline
Cloud Storage was created with object versioning enabled to meet PCI DSS requirements.

A log sink was configured:
- Cloud Logging → Cloud Storage

Permissions were granted to allow the log sink to write to the storage bucket.

Testing confirmed:
- Logs were successfully captured from simulated attacks
- Data appeared in the storage bucket after processing delays (not instantaneous)

This established a reliable audit trail for captured activity.

---

## Traffic Simulation
Traffic simulation was implemented using a script created by Mari (`simulator.py` in the traffic-gen folder).

This script generates different types of attack traffic that the honeypot captures. It serves as the primary way to test the full pipeline under realistic conditions.

---

## Event Processing Pipeline
This phase introduced real-time processing and classification.

Firestore was created to store processed events.

Two Pub/Sub topics were configured:
1. `cloudhoney-events`
   - Receives raw honeypot logs from Cloud Logging via a log sink
2. `cloudhoney-alerts`
   - Receives alerts triggered by detection rules

A second log sink was created:
- Cloud Logging → Pub/Sub  
This was necessary because each log sink can only have one destination, and the original storage sink needed to remain for compliance.

IAM roles were updated to allow the Cloud Function to receive Pub/Sub events.

The `classify_event` Cloud Function was implemented:
- Processes incoming events
- Applies 5 detection rules
- Stores results in Firestore
- Publishes alerts to the alerts topic when rules are triggered

All function code is located under `functions/classify_event` in the repository.

---

## End-to-End Validation
The full pipeline was tested:

Simulator → Honeypot → Cloud Logging → Pub/Sub → Cloud Function → Firestore + Alerts

Multiple attack scenarios were executed, including:
- Credential stuffing
- Port scanning
- Wire transfer probing
- Payment API abuse
- Account takeover

Validation steps included:
- Confirming logs appeared in Cloud Logging
- Verifying Cloud Function execution
- Checking Firestore for stored events
- Reviewing function logs for triggered rules

All scenarios were successfully processed and stored.

---

## Alerting System
Secret Manager was configured to securely store the SendGrid API key.

Permissions were granted to allow the CloudHoney application to access the secret.

The `deliver_alert` Cloud Function was created:
- Sends email alerts when detection rules trigger

Testing included:
- Sending test messages
- Running real traffic scenarios
- Confirming email delivery

Cloud Scheduler was configured to automate function execution and was tested both manually and automatically.

This phase also aligns with compliance considerations:
- PCI DSS controls (6.4.3, 3.5/3.6, 7.1, 10.2)
- CAN-SPAM sender verification

---

## Dashboard Deployment
The dashboard was implemented and deployed using Cloud Run.

Key components:
- `app.py` handles backend logic and Firestore queries
- `Dockerfile` defines the container
- `index.html` provides the frontend interface

The dashboard visualizes processed attack data and system activity.

Deployment resulted in a public service URL:
- https://cloudhoney-dashboard-469515019943.us-east1.run.app/

Testing confirmed that simulated attacks were reflected in the dashboard in near real-time.

---

## Monitoring & Alerts
Monitoring was configured to ensure system reliability.

A notification channel was created for alerts.

Three alert policies were implemented:
1. Honeypot VM uptime missing for 5 minutes (CRITICAL)
2. Cloud Function error rate >10% over 5 minutes (HIGH)
3. Pub/Sub backlog >100 messages for 5 minutes (MEDIUM)

A Cloud Monitoring dashboard was created to provide an overall system health view.

End-to-end monitoring was tested:
- Email alerts were triggered
- Incident logs were generated and reviewed

---

## Final State
At the conclusion of implementation, the CloudHoney system successfully:
- Simulates attack traffic
- Captures activity through a deployed honeypot
- Processes and classifies events in real time
- Stores structured data in Firestore
- Sends alert notifications
- Visualizes activity through a deployed dashboard
- Monitors system health with automated alerts

Each component was validated individually and as part of the full pipeline to ensure reliability and correctness.