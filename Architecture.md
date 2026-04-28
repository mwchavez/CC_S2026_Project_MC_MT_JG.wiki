# Architecture — Identity & Access Management (IAM)

**Project:** CloudHoney  
**Environment:** Google Cloud Platform (GCP)  
**Region:** us-central1  

---

## Overview

CloudHoney is designed using the **principle of least privilege**, meaning every user and service is granted only the permissions required to perform its function — nothing more.

This approach reduces risk, limits potential damage from compromised accounts, and aligns with security expectations in financial environments.

GCP IAM is implemented across three levels:

- **Project-level roles** — broad access across all resources  
- **Resource-level roles** — scoped to specific services  
- **Service accounts** — non-human identities used by applications  

CloudHoney uses all three to maintain separation of responsibilities and secure system interactions.

---

## Team Access Model

Each team member is assigned access based on their role within the project.

| Team Member | Role | IAM Permission | Purpose |
|---|---|---|---|
| Moses | Project Lead | Owner | Full control for infrastructure, IAM, and system integration |
| Marissa | Developer | Editor | Build and deploy application components |
| Juliana | Security & Documentation | Viewer | Review configurations and document security decisions |

### Design Decision

While GCP supports highly granular custom roles, predefined roles were used for clarity and simplicity.

- Ensures clear separation of duties  
- Reduces complexity for a short-term project  
- Maintains enough restriction to prevent misuse  

In a production environment, custom roles would be preferred for tighter control.

---

## Service Account Design

CloudHoney uses a dedicated service account for all application-level operations.

### Service Account

- **Name:** cloudhoney-app-sa  
- **Purpose:** Allows the honeypot and processing pipeline to interact with GCP services securely  
- **Authentication:** Managed internally by GCP (no keys stored or downloaded)

This ensures:
- No hardcoded credentials  
- No exposed API keys  
- Fully auditable access behavior  

---

## Service Account Permissions

The service account is intentionally limited to only the roles required for system functionality:

| Role | Access Level | Purpose |
|---|---|---|
| Logging Writer | Write-only | Send honeypot logs to Cloud Logging |
| Datastore User | Read/Write | Store and retrieve events in Firestore |
| Pub/Sub Publisher | Publish-only | Send alert messages |
| Secret Manager Accessor | Read-only | Retrieve API keys securely at runtime |
| Storage Object Creator | Write-only | Store logs in Cloud Storage |

### Why This Matters

Each role is scoped to prevent unnecessary access:

- No ability to modify infrastructure  
- No ability to delete stored data  
- No access to unrelated services  

This ensures the system can operate normally while minimizing security risk.

---

## Access Restrictions

To reinforce the least-privilege model, the service account **cannot**:

- Create or delete cloud resources  
- Modify IAM roles or permissions  
- Access billing information  
- Manage Pub/Sub topics or subscriptions  
- Create or delete secrets  
- Delete Firestore data  
- Read or delete Cloud Storage objects  

This ensures the account is strictly limited to operational tasks.

---
## Architecture Diagram

<p align="center">
  <img src="https://github.com/user-attachments/assets/15d6cee8-8655-4bb6-ab14-1b4c16569c19" width="450"/>
  <br>
  <em>Figure: CloudHoney end-to-end architecture pipeline</em>
</p>


## Security Design Summary

The IAM architecture is designed to:

- Enforce strict separation between users and services  
- Prevent privilege escalation  
- Protect sensitive data and credentials  
- Maintain full visibility into access behavior  

All authentication activity is logged through GCP, ensuring traceability and accountability.

---

## Compliance Alignment

CloudHoney’s IAM design reflects common financial security requirements:

- **PCI DSS — Access Control**  
  Access is restricted based on job responsibility  

- **PCI DSS — Authentication**  
  Each user has a unique identity with no shared credentials  

- **GLBA Safeguards Rule**  
  Access controls are applied to protect sensitive systems  

- **Secure Credential Handling**  
  No secrets are stored in code or configuration files  

Although CloudHoney uses simulated data, these controls mirror real-world security expectations.

---

## Verification

IAM configuration can be verified using GCP Cloud Shell:

```bash
gcloud projects get-iam-policy cloudhoney-sp26
```

This confirms:
- Assigned roles  
- Service account permissions  
- Access boundaries  

---

## Future Improvements

If deployed in a production environment, the following improvements would be recommended:

- Replace basic roles with custom IAM roles  
- Enforce multi-factor authentication for all users  
- Implement VPC Service Controls for additional isolation  
- Use organization-level policies to restrict permissions globally  

---

## Summary

CloudHoney’s IAM design prioritizes control, visibility, and simplicity.

By enforcing least privilege across both users and services, the system reduces risk while maintaining the functionality needed to support a full security monitoring pipeline.