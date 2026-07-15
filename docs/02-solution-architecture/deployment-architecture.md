# Synapse Deployment Architecture

> Enterprise Integration Suite for ServiceNow

**Document:** Deployment Architecture  
**Version:** 0.1.0  
**Status:** Draft

---

# 1. Introduction

This document defines how Synapse is deployed, distributed, and maintained within ServiceNow environments.

The objective is to establish deployment models that support enterprise customers, development teams, testing environments, and future ServiceNow Store distribution.

---

# 2. Deployment Principles

Synapse deployment follows these principles:

## Upgrade Safe

All application components must support controlled upgrades.

---

## Environment Separation

Development, testing, and production environments must remain isolated.

---

## Controlled Promotion

Changes must follow a controlled promotion lifecycle.

---

## Enterprise Governance

Deployments must support approval and audit requirements.

---

# 3. ServiceNow Environment Model

Typical enterprise deployment:

```mermaid
flowchart LR

DEV[Development Instance]

TEST[Test Instance]

UAT[User Acceptance Instance]

PROD[Production Instance]


DEV --> TEST

TEST --> UAT

UAT --> PROD
```

---

# 4. Application Deployment Model

Synapse is distributed as a Scoped Application.

Application identity:

| Attribute | Value |
|---|---|
| Application Type | Scoped Application |
| Scope Prefix | x_synapse |
| Platform | ServiceNow App Engine |
| Distribution | Store / Private Deployment |

---

# 5. Deployment Components

The application package contains:

```text
Synapse Application

|
├── Tables
|
├── Roles
|
├── ACL Rules
|
├── Script Includes
|
├── Business Rules
|
├── UI Components
|
├── REST APIs
|
├── Scheduled Jobs
|
└── Configuration Data
```

---

# 6. Development Lifecycle

The recommended lifecycle:

```mermaid
flowchart TD

A[Development]

B[Code Review]

C[Testing]

D[Approval]

E[Deployment]

F[Production]


A --> B

B --> C

C --> D

D --> E

E --> F
```

---

# 7. Configuration Deployment

Synapse configuration must distinguish between:

## Application Configuration

Distributed with the application.

Examples:

- Default records
- System properties
- Roles

---

## Customer Configuration

Created by customers.

Examples:

- Integrations
- Credentials
- Mappings
- Endpoints

---

# 8. Update Strategy

Updates must preserve:

- Customer configurations
- Custom extensions
- Integration history
- Execution records

---

# 9. ServiceNow Store Deployment

Future Store publication requires:

- Application certification
- Security validation
- Automated testing
- Documentation
- Version management

---

# 10. Customer Deployment Models

Synapse supports:

## Model A - Single Instance

One organization manages the application.

---

## Model B - Enterprise Instance

Large organization with multiple departments.

---

## Model C - Managed Service Provider

Provider manages multiple customers.

---

## Model D - Domain Separation

Organizations using ServiceNow domain architecture.

---

# 11. Rollback Strategy

Deployment rollback must consider:

- Application version rollback
- Configuration recovery
- Data preservation
- Execution history retention

---

# 12. Environment Configuration

Each environment may contain different settings:

| Configuration | Development | Production |
|---|---|---|
| Logging Level | Debug | Standard |
| Endpoints | Test URLs | Production URLs |
| Credentials | Development Secrets | Production Secrets |
| Retry Policy | Reduced | Enterprise |

---

# 13. Deployment Governance

Production deployments should include:

- Change approval
- Testing evidence
- Release notes
- Deployment validation

---

# 14. Conclusion

The Synapse deployment architecture provides a controlled and scalable approach for distributing and maintaining the platform across different ServiceNow environments.

The model supports enterprise customers while maintaining compatibility with future ServiceNow Store requirements.