# Synapse Tables Design

> Enterprise Integration Suite for ServiceNow

**Document:** Tables Design  
**Version:** 0.1.0  
**Status:** Draft

---

# 1. Introduction

This document defines the database structure of the Synapse Scoped Application.

The objective is to describe the core tables, relationships, purposes, and design principles used by Synapse.

The data model follows a metadata-driven approach, allowing multiple integration scenarios without creating custom tables for each external system.

---

# 2. Data Model Principles

The Synapse data model follows these principles:

## Generic Architecture

The platform must support multiple integration types without redesigning the database.

---

## Configuration Driven

Integration behavior is stored as configuration records.

---

## Auditability

All important operations must be traceable.

---

## Extensibility

The model must support future modules and custom extensions.

---

# 3. Core Data Model

High-level relationship:

```mermaid
erDiagram

INTEGRATION ||--o{ CONNECTOR : uses

INTEGRATION ||--o{ MAPPING : contains

INTEGRATION ||--o{ EXECUTION : generates

INTEGRATION ||--o{ VERSION : has

CONNECTOR ||--o{ AUTHENTICATION : requires

EXECUTION ||--o{ PAYLOAD : stores
```

---

# 4. Integration Table

## Technical Name

```
x_synapse_integration
```

## Purpose

Stores the main definition of an integration.

---

## Fields

| Field | Type | Description |
|---|---|---|
| Number | Auto Number | Integration identifier |
| Name | String | Integration name |
| Description | String | Business description |
| Active | Boolean | Integration status |
| Direction | Choice | Inbound, Outbound, Bidirectional |
| Source System | String | Origin platform |
| Target System | String | Destination platform |
| Owner | Reference | Responsible user |
| Status | Choice | Draft, Active, Disabled |
| Version | String | Current version |
| Created By | System | Record creator |
| Created On | System | Creation date |

---

# 5. Connector Table

## Technical Name

```
x_synapse_connector
```

## Purpose

Defines how Synapse communicates with external systems.

---

## Fields

| Field | Type | Description |
|---|---|---|
| Name | String | Connector name |
| Type | Choice | REST, SOAP, Webhook |
| Endpoint | URL | Communication endpoint |
| HTTP Method | Choice | GET, POST, PUT, DELETE |
| Timeout | Integer | Request timeout |
| Active | Boolean | Connector availability |
| Integration | Reference | Related integration |

---

# 6. Authentication Table

## Technical Name

```
x_synapse_authentication
```

## Purpose

Stores authentication configuration references.

---

## Fields

| Field | Type | Description |
|---|---|---|
| Name | String | Authentication name |
| Type | Choice | OAuth, Token, Basic |
| Credential Reference | Reference | Secure credential |
| Token Status | Choice | Active, Expired |
| Expiration Date | Date | Token expiration |
| Auto Renewal | Boolean | Enable renewal |

---

# 7. Mapping Table

## Technical Name

```
x_synapse_mapping
```

## Purpose

Defines source and target field relationships.

---

## Fields

| Field | Type | Description |
|---|---|---|
| Integration | Reference | Related integration |
| Source Table | String | ServiceNow table |
| Source Field | String | Source attribute |
| Target Field | String | External attribute |
| Mapping Type | Choice | Direct, Script |
| Transformation Rule | Script | Optional logic |
| Active | Boolean | Mapping status |

---

# 8. Execution Table

## Technical Name

```
x_synapse_execution
```

## Purpose

Stores every integration execution.

---

## Fields

| Field | Type | Description |
|---|---|---|
| Execution Number | Auto Number | Execution identifier |
| Integration | Reference | Executed integration |
| Status | Choice | Pending, Running, Completed, Failed |
| Started At | Date Time | Start time |
| Finished At | Date Time | End time |
| Duration | Integer | Execution duration |
| Retry Count | Integer | Number of attempts |
| Error Message | String | Failure information |

---

# 9. Payload Table

## Technical Name

```
x_synapse_payload
```

## Purpose

Stores request and response information.

---

## Fields

| Field | Type | Description |
|---|---|---|
| Execution | Reference | Related execution |
| Type | Choice | Request, Response |
| Content Type | String | JSON/XML |
| Payload Data | Large Text | Payload content |
| Size | Integer | Payload size |

---

# 10. Version Table

## Technical Name

```
x_synapse_version
```

## Purpose

Stores integration configuration history.

---

## Fields

| Field | Type | Description |
|---|---|---|
| Integration | Reference | Related integration |
| Version | String | Version number |
| Status | Choice | Draft, Published |
| Configuration Snapshot | JSON | Stored configuration |
| Published By | Reference | Publisher |

---

# 11. Relationship Model

Example:

```text
Integration

|

├── Connector

├── Authentication

├── Mapping

├── Version

└── Execution

        |

        └── Payload
```

---

# 12. Multi-Tenant Support

The model supports:

## Standard Instance

Single organization.

---

## Domain Separation

Records follow ServiceNow domains.

---

## Customer Isolation

Optional customer ownership model.

---

# 13. Audit Fields

All tables should include:

- Created by
- Created date
- Updated by
- Updated date

---

# 14. Index Strategy

Recommended indexes:

| Table | Field |
|---|---|
| Integration | Active |
| Execution | Status |
| Execution | Created Date |
| Payload | Execution Reference |
| Mapping | Integration Reference |

---

# 15. Future Tables

Potential future entities:

```
x_synapse_alert

x_synapse_metric

x_synapse_template

x_synapse_connector_package

x_synapse_marketplace_extension
```

---

# 16. Conclusion

The Synapse table architecture provides a flexible foundation for managing enterprise integrations.

The metadata-driven approach allows scalability, maintainability, and compatibility with multiple integration scenarios.