# Synapse C4 Architecture Model

> Enterprise Integration Suite for ServiceNow

**Document:** C4 Architecture Model  
**Version:** 0.1.0  
**Status:** Draft

---

# 1. Introduction

This document describes the Synapse architecture using the C4 Model approach.

The C4 Model provides different levels of abstraction to represent software architecture:

- Context Diagram
- Container Diagram
- Component Diagram
- Code Diagram

The objective is to provide a clear understanding of the system structure for architects, developers, administrators, and stakeholders.

---

# 2. Level 1 - System Context Diagram

The system context represents Synapse and its relationship with external actors and systems.

```mermaid
flowchart TB

User[Enterprise Users]

SN[ServiceNow Platform]

Synapse[Synapse Enterprise Integration Suite]

External[External Enterprise Systems]

User --> Synapse

Synapse --> SN

Synapse <--> External
```

---

# 3. External Actors

## ServiceNow Users

Users interact with Synapse through ServiceNow interfaces.

Examples:

- Administrators
- Developers
- Architects
- Operators

---

## External Systems

Systems integrated with ServiceNow.

Examples:

- ERP
- CRM
- Identity Providers
- Monitoring Platforms
- Custom Applications

---

# 4. Level 2 - Container Diagram

The container diagram represents the main architectural building blocks.

```mermaid
flowchart TB

UI[Synapse Workspace]

Config[Configuration Layer]

Connector[Connector Framework]

Mapping[Mapping Engine]

Execution[Execution Engine]

Security[Authentication Framework]

Monitor[Monitoring Engine]

DB[(ServiceNow Database)]

UI --> Config

Config --> Connector

Config --> Mapping

Connector --> Execution

Security --> Execution

Execution --> Monitor

Config --> DB

Execution --> DB

Monitor --> DB
```

---

# 5. Container Responsibilities

## Synapse Workspace

Responsible for user interaction.

Responsibilities:

- Administration
- Configuration
- Monitoring
- Management

---

## Configuration Layer

Responsible for metadata management.

Stores:

- Integrations
- Connectors
- Mappings
- Policies
- Rules

---

## Connector Framework

Responsible for communication.

Responsibilities:

- HTTP communication
- Request handling
- Response processing

---

## Mapping Engine

Responsible for data transformation.

Capabilities:

- Field mapping
- Dot walking
- Transformations
- Conditional logic

---

## Execution Engine

Responsible for processing integration transactions.

Responsibilities:

- Trigger processing
- Payload generation
- Execution control
- Response handling

---

## Authentication Framework

Responsible for secure communication.

Responsibilities:

- Credential handling
- Token management
- Authentication providers

---

## Monitoring Engine

Responsible for operational visibility.

Responsibilities:

- Execution history
- Error tracking
- Metrics
- Audit information

---

# 6. Level 3 - Component Diagram

The Execution Engine contains the following components:

```mermaid
flowchart TB

Trigger[Integration Trigger]

Builder[Payload Builder]

Auth[Authentication Resolver]

Client[HTTP Client]

Processor[Response Processor]

Logger[Execution Logger]

Trigger --> Builder

Builder --> Auth

Auth --> Client

Client --> Processor

Processor --> Logger
```

---

# 7. Execution Flow

The execution lifecycle:

```mermaid
sequenceDiagram

participant S as ServiceNow
participant E as Execution Engine
participant A as Authentication
participant C as Connector
participant X as External System

S->>E: Trigger Integration

E->>A: Resolve Credentials

A-->>E: Authentication Data

E->>C: Build Request

C->>X: Send Payload

X-->>C: Response

C-->>E: Process Response

E->>S: Store Execution Result
```

---

# 8. Architectural Boundaries

Synapse follows clear boundaries:

| Layer | Responsibility |
|---|---|
| Workspace | User interaction |
| Configuration | Integration definition |
| Connector | Communication |
| Mapping | Transformation |
| Execution | Processing |
| Security | Authentication |
| Monitoring | Operations |

---

# 9. Benefits of C4 Modeling

The C4 model provides:

- Clear architecture communication
- Faster onboarding
- Better technical documentation
- Reduced architectural ambiguity

---

# 10. Conclusion

The C4 model establishes a shared architectural language for Synapse.

It allows different audiences to understand the platform from strategic to technical perspectives.