# Diagram

![DBUMT-application-architecture drawio](https://github.com/user-attachments/assets/006bd9f0-a9f4-41e1-986f-1defcb49f381)

# Security

DBUMT is architected and built to adhere to OCIO Information Security Standards.

### Authentication

Authentication for IDIR are offered via integration with an instance of Keycloak SSO, hosted by Platform Services.
All users must either have an active `IDIR` account to log in to DBUMT.
These users must then enter a B.C. Geographic Warehouse active `Oracle ID`. This ID will be verified before a user is able to view information or use any tools hosted within DBUMT. 

#### Technology

- OAuth2.0
- Open ID Connect (OIDC)
- HTTPS
- SSL

### Authorization

Any B.C. Government employee with a valid IDIR and BCGW Oracle ID are able to use DBUMT and it's services.

### Hosting

The hosting platform used for DBUMT is OpenShift.

### Database

The API database used for storing password requirements and service logs is hosted in the OpenShift environment. It uses MongoDB backups will likely be set up in S3.
External access is not available. Internal access is only available within the OpenShift Project to approved Pods.
There is a separation of account permissions. The account solely for application use has the minimum permissions needed for the application's operation.

## IM/IT Standards

### Appropriate Use

#### Guidelines on the Use of Open Source Software

All software, frameworks, tools used and built by or for DBUMT is presently Open Source.
DBUMT is built under the Apache 2.0 license.

#### Electronic Signatures Guide

Presently DBUMT does not provide any electronic signatures.
All signatures are provided externally through standard/historical processes.

### Software Development

#### Development Standards for Information Systems

All documentation of requirements and constraints is documented in the following locations: Jira, Confluence, GitHub.
All documentation is visible and reviewed through Scrum Project Management processes and peer reviewed through Pull Requests within GitHub.
All requirements and constraints are approved through Scrum Project Management processes (i.e. Backlog Refinement, Sprint Planning).

Testing is performed through the following; Manual Developer Testing, Manual QA Testing, Automated unit-test, Automated integration test, UAT Testing, CodeQL static analysis, and Code Climate reporting.

#### REST API Development Standard

The DBUMT API is a RESTful implementation.
It is accessible externally but requires authentication via OAuth2.0.
All HTTP methods are applied appropriately.
URLS only identify a single resource type.
Presently DBUMT only supports output formats (JSON).
The API is versioned and all URLs adhere to their version.

### Information Management

#### Data Administration Standard

All data entered into DBUMT is currently hosted within the database.
The database model is available on the [Database]() wiki page.

#### Date & Time

All dates and times are stored as UTC within the database.

### IT Security

#### Application & Web Development & Deployment

DBUMT has been designed and developed with the latest stable released software, frameworks and tools. It follows an update process that ensures that the main technologies and relevant dependencies are using the most recent stable version.
GitHub (Dependabot) provides regular scans for vulnerabilities found within dependencies and submits regular Pull Requests (PR).

#### Database Security Standard for Information Protection (DSSIP)

Direct access to the database and its host container is only possible through access to the appropriate OpenShift Project.
