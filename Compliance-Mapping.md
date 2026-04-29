# Compliance Mapping

## Overview

This page maps the CloudHoney system to relevant financial sector regulatory frameworks. The goal is not to claim full compliance, but to demonstrate how the system’s design aligns with key security, logging, monitoring, and access control principles found in these standards.

CloudHoney focuses on visibility, detection, and response. Its architecture supports audit logging, event classification, alerting, and system monitoring, which are core expectations in financial security frameworks.

The primary frameworks considered are:
- PCI DSS (Payment Card Industry Data Security Standard)
- FFIEC (Federal Financial Institutions Examination Council guidance)
- General secure system design principles for financial systems

---

## PCI DSS Alignment

### Requirement 3: Protect Stored Data (3.5 / 3.6)

CloudHoney stores sensitive configuration data, such as the SendGrid API key, using Secret Manager. This prevents secrets from being exposed in application code or configuration files.

Access to secrets is controlled through IAM, ensuring that only authorized services can retrieve them. This reflects proper key management and controlled access practices.

---

### Requirement 6: Secure System and Application Development (6.4.3)

The system is built using modular components that are deployed and tested independently. Changes to detection logic (such as updates to the `classify_event` function) can be introduced without modifying the entire system.

This separation of components supports controlled updates and reduces the risk of unintended impact when making changes.

---

### Requirement 7: Restrict Access to System Components (7.1)

IAM roles are assigned based on least privilege:
- Administrator access is limited to project-level management
- Editor access is granted only where operational changes are required
- Viewer access is used for read-only roles

Firewall rules further restrict access to the honeypot VM:
- SSH access is limited to trusted IPs
- Application ports are restricted to specific sources

This layered approach enforces access control across both infrastructure and application levels.

---

### Requirement 10: Track and Monitor All Access (10.2)

CloudHoney uses Cloud Logging to capture all honeypot activity as structured logs. These logs include request metadata such as source IP, method, path, and payload data.

Logs are:
- Retained in Cloud Storage with object versioning
- Forwarded to Pub/Sub for real-time processing
- Used as input for event classification and alerting

This supports both auditability and real-time monitoring requirements.

---

## FFIEC Guidance Alignment

### Monitoring and Anomaly Detection

CloudHoney implements detection logic through the `classify_event` Cloud Function. Events are evaluated against defined rules that identify suspicious behavior patterns such as:
- Credential stuffing
- Wire transfer probing
- SQL injection attempts
- Port scanning
- Account enumeration

This aligns with FFIEC expectations for continuous monitoring and anomaly detection in financial systems.

---

### Incident Detection and Response

When detection rules are triggered, alerts are published to a Pub/Sub topic and processed by the `deliver_alert` function. Alerts are then sent via email to notify operators.

This demonstrates a basic incident response workflow:
- Detection of suspicious activity
- Generation of an alert
- Notification of responsible parties

---

### Data Integrity and Logging

All classified events are stored in Firestore, creating a structured record of detected activity. Combined with raw log retention in Cloud Storage, this provides both:
- Original log data (audit trail)
- Processed event data (analysis and reporting)

This separation supports data integrity and traceability.

---

## Monitoring and Operational Resilience

Cloud Monitoring is used to track system health and detect failures in the pipeline.

Alert policies are configured for:
- Honeypot VM availability (uptime monitoring)
- Cloud Function error rates
- Pub/Sub message backlog

These controls help identify when the system is no longer functioning as expected, supporting operational resilience.

The monitoring design avoids unnecessary exposure by using internal metrics rather than public uptime checks for restricted services.

---

## Limitations

CloudHoney is designed as a demonstration of security concepts and does not represent a fully compliant production system.

The system focuses on detection and visibility rather than full preventative controls. It does not include features such as network segmentation enforcement, advanced access auditing across all services, or complete encryption management strategies beyond what is natively provided by Google Cloud.

Detection logic is rule-based and limited to predefined scenarios. While effective for demonstrating specific attack patterns, it does not include adaptive or machine learning-based detection.

Alerting is implemented through email notifications only. There is no integration with a centralized incident response platform or ticketing system.

User access control is implemented through IAM roles, but there is no additional application-level authentication or role-based access within the dashboard itself.

Monitoring is focused on core pipeline health and does not include deeper performance tuning, scaling strategies, or long-term reliability engineering practices.

Because of these limitations, CloudHoney should be viewed as a proof-of-concept system that aligns with key regulatory principles, rather than a complete compliance solution.

---

## Summary

CloudHoney is not a full compliance solution, but its architecture reflects key principles found in financial sector security frameworks.

The system demonstrates:
- Controlled access through IAM and firewall rules
- Secure handling of sensitive data using Secret Manager
- Comprehensive logging and audit trail retention
- Real-time detection and classification of suspicious activity
- Alerting and notification workflows
- Monitoring of system health and pipeline reliability

Together, these elements show how a cloud-based detection system can align with regulatory expectations for visibility, control, and response.