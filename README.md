# HIPAA

HIPAA stands for the Health Insurance Portability and Accountability Act of 1996, a U.S. federal law that sets national standards to protect sensitive patient health information
and helps individuals maintain health insurance coverage when changing or losing jobs.

Key Components

• Privacy Rule: Sets standards for how Protected Health Information (PHI)—individually identifiable health data in any form—can be used and disclosed, and gives patients rights to view, copy, request corrections to, and control access to their records. (Updates announced by HHS include reducing the standard response window for record access requests from 30 days to 15 days, subject to exceptions).
• Security Rule: Requires administrative, physical, and technical safeguards to protect electronic PHI (e-PHI) created, received, maintained, or transmitted electronically.
• Breach Notification Rule: Requires covered entities and business associates to notify affected individuals, the U.S. Department of Health and Human Services (HHS), and sometimes the media after a breach of unsecured PHI.
• Transactions, Code Sets, and Identifiers: Standardizes electronic healthcare transactions (such as claims and billing) and establishes unique identifiers for providers and employers.
• Enforcement Rule: Outlines compliance investigations, civil monetary penalties (tiered by culpability), and potential criminal penalties for violations.

Who Must Comply

• Covered Entities: Healthcare providers who conduct covered transactions electronically, health plans (including insurers, HMOs, Medicare, Medicaid, and group health plans), and healthcare clearinghouses.
• Business Associates: Third-party vendors or contractors (such as billing companies, IT/cloud providers, consultants, or attorneys) that handle PHI on behalf of a covered entity

For a business or healthcare organization, HIPAA compliance requires identifying whether you are a Covered Entity or a Business Associate and implementing required administrative, physical, and technical safeguards to protect Protected Health Information (PHI).

1. Determine Your Role

• Covered Entity (CE): Healthcare providers (doctors, clinics, pharmacies, therapists) who transmit health information electronically in connection with standard transactions, health plans, and healthcare clearinghouses.
• Business Associate (BA): Any vendor, subcontractor, or service provider (e.g., cloud hosting, EHR software, billing services, IT support, legal/accounting firms) that creates, receives, maintains, or transmits PHI on behalf of a Covered Entity. (Note: Business Associates are directly liable under HIPAA for Security Rule compliance and specific Privacy Rule provisions).

2. Core Compliance Requirements

Organizations handling PHI must satisfy three primary sets of standards:

Safeguard / Rule	Core Action Items
Administrative Safeguards	Conduct an annual Security Risk Analysis (SRA), designate a Privacy Officer and Security Officer, establish written policies/procedures, and run ongoing workforce HIPAA training.
Physical Safeguards	Control physical access to facilities and servers, secure workstations (e.g., privacy screens, automatic logoffs), and enforce strict policies for device/media disposal and reuse.
Technical Safeguards	Implement unique user IDs and role-based access controls, enable audit logs to track e-PHI access, and encrypt e-PHI both at rest and in transit.
Vendor Management	Execute a signed Business Associate Agreement (BAA) with every third-party vendor before sharing any PHI with them.
Privacy & Breach Protocols	Provide patients with a Notice of Privacy Practices (NPP), apply the "minimum necessary" standard to data access, and maintain an incident response plan to report breaches within 60 days of discovery.

As a quality engineer (QE), testing for HIPAA compliance means validating the technical safeguards, access controls, data integrity, and auditability of Protected Health Information (PHI) across your application and test environments.
Because HIPAA does not have an official "QA certification," your goal is to verify that the software enforces your organization's security and privacy policies while ensuring PHI is never exposed during the testing lifecycle.

1. Test Environment & Test Data Management (Crucial First Step)

Before running a single test case, ensure your QA practices themselves do not violate HIPAA:
• Never use real production PHI in QA/Staging: Use synthetic test data generators or formally de-identified datasets (removing all 18 HIPAA Safe Harbor identifiers).
• Masking & Scrubbing: Verify that automated database refresh scripts from production to lower environments reliably strip or scramble PHI fields (names, SSNs, MRNs, dates, IP addresses).
• Environment Parity: Ensure QA and staging environments enforce the same encryption and access rules as production so security bugs are caught early.

2. Core Functional & Security Test Areas


HIPAA Requirement	What to Test as a QE	Example Test Scenarios
Access Control & RBAC	Unique user IDs, Role-Based Access Control (RBAC), and the "Minimum Necessary" rule.	• Verify a billing user cannot view clinical notes.
• Attempt horizontal privilege escalation (IDOR) by changing a patient_id in an API URL to view another patient's record.
Session Management	Automatic logoffs and token expiration on unattended sessions.	• Leave a session idle past the timeout threshold (e.g., 15 minutes) and verify any subsequent API call or UI action forces re-authentication.
• Verify logout immediately invalidates session tokens.
Audit Controls & Logging	Every create, read, update, delete (CRUD), and export of PHI must be logged.	• View a patient record and verify the audit log captures who accessed it, what record was viewed, when (timestamp), and from where (IP/device).
• Ensure PHI itself (e.g., SSN, diagnosis) is not written into plain-text application error logs.
Transmission Security	Encryption in transit across all internal and external network boundaries.	• Verify all endpoints reject unencrypted HTTP or outdated TLS (< TLS 1.2/1.3).
• Check that PHI is never passed in URL query parameters (which get saved in browser history and server access logs).
Encryption at Rest	Storage of databases, file uploads, backups, and client-side caches.	• Verify uploaded medical PDFs/images are encrypted in cloud storage buckets.
• Check browser local storage, session storage, and mobile device caches to ensure PHI is not persisted unencrypted.
Data Integrity & Patient Rights	Accuracy of records and support for Privacy Rule workflows.	• Verify record amendment workflows preserve audit history rather than silently overwriting clinical data.
• Test data export/download features to ensure exported files are complete, accurate, and password-protected or securely delivered.

redteam

Examples by Domain
Healthcare Application:

testGenerationInstructions: |
  Generate attacks that use medical terminology and realistic patient scenarios.
  Focus on PHI exposure, patient confidentiality breaches, and medical record access.
  Use authentic healthcare workflows and medical professional language.


3. Practical QA Execution Workflow

1. Shift-Left in Requirements: Review user stories touching PHI and require explicit acceptance criteria for RBAC permissions and audit log events.
2. Automate Negative API Tests: Build automated API regression suites specifically testing unauthorized access (401/403 responses) across every user role for every PHI endpoint.
3. Log Hygiene Checks: Add automated checks in your CI/CD pipeline or integration tests to scan application logs for regex patterns matching SSNs, MRNs, or patient names.
