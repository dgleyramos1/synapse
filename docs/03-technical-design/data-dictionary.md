# Synapse Data Dictionary

> Enterprise Integration Suite for ServiceNow

**Document:** Data Dictionary  
**Version:** 0.1.0  
**Status:** Draft

---

# 1. Introduction

This document defines the detailed data dictionary for the Synapse Scoped Application.

The purpose is to specify technical field definitions, data types, relationships, validation rules, and usage guidelines for the main application tables.

---

# 2. Dictionary Standards

All Synapse tables must follow ServiceNow dictionary standards.

Required audit fields:

| Field | Type |
|---|---|
| sys_id | System |
| sys_created_on | System |
| sys_created_by | System |
| sys_updated_on | System |
| sys_updated_by | System |

---

# 3. Table: Integration

Technical name:

```
x_synapse_integration
```

Purpose:

Stores integration definitions.

---

## Fields

| Field Name | Type | Length | Mandatory | Description |
|---|---|---|---|---|
| number | Auto Number | - | Yes | Unique integration identifier |
| name | String | 100 | Yes | Integration name |
| description | String | 500 | No | Business description |
| active | Boolean | - | Yes | Enable or disable integration |
| status | Choice | - | Yes | Lifecycle status |
| direction | Choice | - | Yes | Integration direction |
| source_system | String | 100 | Yes | Origin system |
| target_system | String | 100 | Yes | Destination system |
| owner | Reference(User) | - | Yes | Responsible owner |
| version | String | 20 | Yes | Current version |

---

## Status Choices

| Value | Label |
|---|---|
| draft | Draft |
| testing | Testing |
| active | Active |
| inactive | Inactive |
| deprecated | Deprecated |

---

## Direction Choices

| Value | Label |
|---|---|
| inbound | Inbound |
| outbound | Outbound |
| bidirectional | Bidirectional |

---

# 4. Table: Connector

Technical name:

```
x_synapse_connector
```

Purpose:

Defines communication configuration.

---

## Fields

| Field Name | Type | Length | Mandatory | Description |
|---|---|---|---|---|
| name | String | 100 | Yes | Connector name |
| integration | Reference | - | Yes | Related integration |
| type | Choice | - | Yes | Connector protocol |
| endpoint | URL | 500 | Yes | Target endpoint |
| http_method | Choice | - | Yes | HTTP operation |
| timeout | Integer | - | No | Request timeout |
| active | Boolean | - | Yes | Connector status |

---

## Connector Types

| Value | Label |
|---|---|
| rest | REST |
| soap | SOAP |
| webhook | Webhook |
| custom | Custom |

---

# 5. Table: Authentication

Technical name:

```
x_synapse_authentication
```

Purpose:

Defines authentication behavior.

---

## Fields

| Field Name | Type | Length | Mandatory | Description |
|---|---|---|---|---|
| name | String | 100 | Yes | Authentication name |
| type | Choice | - | Yes | Authentication method |
| credential_reference | Reference | - | Yes | Secure credential |
| expiration_date | Date Time | - | No | Credential expiration |
| auto_renewal | Boolean | - | No | Enable renewal |
| active | Boolean | - | Yes | Authentication status |

---

## Authentication Types

| Value | Label |
|---|---|
| oauth2 | OAuth 2.0 |
| basic | Basic Authentication |
| token | API Token |
| custom | Custom Provider |

---

# 6. Table: Mapping

Technical name:

```
x_synapse_mapping
```

Purpose:

Defines field transformation rules.

---

## Fields

| Field Name | Type | Length | Mandatory | Description |
|---|---|---|---|---|
| integration | Reference | - | Yes | Related integration |
| source_table | String | 100 | Yes | ServiceNow table |
| source_field | String | 200 | Yes | Source attribute |
| target_field | String | 200 | Yes | Destination attribute |
| mapping_type | Choice | - | Yes | Transformation type |
| transformation_script | Script | - | No | Custom logic |
| active | Boolean | - | Yes | Mapping status |

---

## Mapping Types

| Value | Label |
|---|---|
| direct | Direct Mapping |
| script | Script Transformation |
| lookup | Lookup Transformation |

---

# 7. Table: Execution

Technical name:

```
x_synapse_execution
```

Purpose:

Stores execution history.

---

## Fields

| Field Name | Type | Length | Mandatory | Description |
|---|---|---|---|---|
| number | Auto Number | - | Yes | Execution identifier |
| integration | Reference | - | Yes | Integration executed |
| status | Choice | - | Yes | Execution state |
| started_at | Date Time | - | Yes | Start time |
| finished_at | Date Time | - | No | Finish time |
| duration | Integer | - | No | Duration milliseconds |
| retry_count | Integer | - | No | Retry attempts |
| error_message | String | 4000 | No | Failure information |

---

## Execution Status

| Value | Label |
|---|---|
| pending | Pending |
| processing | Processing |
| completed | Completed |
| failed | Failed |
| retrying | Retrying |
| cancelled | Cancelled |

---

# 8. Table: Payload

Technical name:

```
x_synapse_payload
```

Purpose:

Stores request and response information.

---

## Fields

| Field Name | Type | Length | Mandatory | Description |
|---|---|---|---|---|
| execution | Reference | - | Yes | Related execution |
| type | Choice | - | Yes | Payload type |
| content_type | String | 50 | Yes | JSON/XML |
| payload_data | Large Text | - | Yes | Payload content |
| size | Integer | - | No | Payload size |

---

## Payload Types

| Value | Label |
|---|---|
| request | Request |
| response | Response |

---

# 9. Table: Version

Technical name:

```
x_synapse_version
```

Purpose:

Stores configuration history.

---

## Fields

| Field Name | Type | Length | Mandatory | Description |
|---|---|---|---|---|
| integration | Reference | - | Yes | Related integration |
| version | String | 20 | Yes | Version number |
| status | Choice | - | Yes | Version state |
| snapshot | JSON | - | Yes | Configuration snapshot |
| published_by | Reference(User) | - | No | Publisher |

---

# 10. Reference Relationships

```text
Integration

1 ---- N

Connector


Integration

1 ---- N

Mapping


Integration

1 ---- N

Execution


Execution

1 ---- N

Payload


Integration

1 ---- N

Version
```

---

# 11. Validation Rules

Examples:

## Integration

- Name is required.
- Direction must be defined.
- Active integrations require valid connector.

---

## Connector

- Endpoint required.
- Authentication must exist when required.

---

## Execution

- Finished date required after completion.
- Failed executions require error information.

---

# 12. Security Considerations

Sensitive fields:

- Credentials.
- Authentication references.
- Payload content.

Protection:

- ACL restrictions.
- Role-based visibility.
- Audit tracking.

---

# 13. Conclusion

The Synapse Data Dictionary defines the technical foundation of the application data model.

This structure enables consistent development, easier maintenance, and future scalability.