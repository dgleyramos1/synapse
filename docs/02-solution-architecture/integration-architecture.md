# Synapse Integration Architecture

> Enterprise Integration Suite for ServiceNow

**Document:** Integration Architecture  
**Version:** 0.1.0  
**Status:** Draft

---

# 1. Introduction

This document defines the integration architecture model used by Synapse.

The objective is to establish a standardized approach for creating, configuring, executing, monitoring, and maintaining integrations between ServiceNow and external systems.

---

# 2. Integration Architecture Principles

Synapse integrations are designed based on the following principles:

## Generic Integration Model

Integrations must not depend on specific tables or systems.

The framework must support:

- Incident
- Request
- Requested Item
- Task
- Change Request
- Change Task
- Problem
- Problem Task
- Custom tables

---

## Configuration Driven

Integration behavior must be controlled through configuration.

Examples:

- Source table
- Target system
- Endpoint
- Authentication
- Field mapping
- Execution rules

---

## Loose Coupling

External systems must communicate through standardized integration components.

The integration engine must avoid direct dependency between business processes and external implementations.

---

## Full Traceability

Every integration transaction must provide:

- Request payload
- Response payload
- Execution status
- Error information
- Processing timeline

---

# 3. Integration Patterns

Synapse supports multiple integration patterns.

---

# 3.1 Outbound Integration

ServiceNow sends information to an external system.

Examples:

- Create incident in external ITSM
- Synchronize requests
- Send approval information

Architecture:

```mermaid
flowchart LR

SN[ServiceNow Record]

Trigger[Integration Trigger]

Engine[Synapse Execution Engine]

External[External System]


SN --> Trigger

Trigger --> Engine

Engine --> External
```

---

# 3.2 Inbound Integration

An external system sends information into ServiceNow.

Examples:

- Create incidents
- Update records
- Synchronize statuses

Architecture:

```mermaid
flowchart LR

External[External System]

API[Synapse API Endpoint]

Engine[Execution Engine]

SN[ServiceNow Records]


External --> API

API --> Engine

Engine --> SN
```

---

# 3.3 Bidirectional Integration

Synchronization occurs between ServiceNow and external systems.

The direction is configurable per integration.

Architecture:

```mermaid
flowchart LR

SN[ServiceNow]

Synapse[Synapse Integration Engine]

External[External System]


SN <--> Synapse

Synapse <--> External
```

---

# 4. Integration Definition Model

Every integration is represented as a managed entity.

Conceptually:

```text
Integration

|
|-- Source System
|
|-- Target System
|
|-- Direction
|
|-- Connector
|
|-- Authentication
|
|-- Mapping
|
|-- Execution Policy
|
|-- Version
|
|-- Ownership
|
|-- Monitoring Rules
```

---

# 5. Integration Processing Flow

```mermaid
flowchart TD

A[Record Event]

B[Identify Integration]

C[Load Configuration]

D[Resolve Authentication]

E[Build Payload]

F[Execute Request]

G[Process Response]

H[Store Execution]

I[Notify Result]


A --> B

B --> C

C --> D

D --> E

E --> F

F --> G

G --> H

H --> I
```

---

# 6. Event Sources

Synapse may start an execution from different sources.

Supported examples:

## Record Events

Triggered by:

- Insert
- Update
- Delete

Examples:

- Incident created
- Change updated

---

## Scheduled Execution

Triggered by:

- Scheduled Jobs
- Synchronization routines

Examples:

- Periodic reconciliation
- Data synchronization

---

## API Invocation

Triggered by:

- External systems
- Applications
- Users

---

## Manual Execution

Triggered by:

- UI Actions
- Administration interface

Examples:

- Retry execution
- Test integration

---

# 7. Integration Configuration Scope

Each integration may have independent configuration.

Examples:

| Configuration | Scope |
|---|---|
| Endpoint | Integration |
| Authentication | Integration |
| Mapping | Integration |
| Retry Policy | Integration |
| Logging Level | Integration |
| Direction | Integration |

---

# 8. Customer Isolation

Synapse supports different customer models.

Supported scenarios:

## Single Customer Instance

All configurations belong to one organization.

---

## Multiple Customers

Configurations are separated by customer ownership.

---

## Domain Separation

Configurations follow ServiceNow domain rules.

---

# 9. Integration Reliability

The architecture includes mechanisms for reliability:

- Retry handling
- Error classification
- Execution history
- Payload replay
- Failure analysis

---

# 10. Security Considerations

Integration communication must support:

- Secure credentials
- Token lifecycle management
- Authentication abstraction
- Access control
- Audit logging

---

# 11. Conclusion

The Synapse integration architecture provides a generic and scalable foundation for managing enterprise integrations.

The architecture allows organizations to connect multiple systems while maintaining governance, security, and operational visibility.