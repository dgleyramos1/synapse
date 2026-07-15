# Synapse Business Rules

> Enterprise Integration Suite for ServiceNow

**Document:** Business Rules Design  
**Version:** 0.1.0  
**Status:** Draft

---

# 1. Introduction

This document defines the Business Rules used by the Synapse Scoped Application.

Business Rules are responsible for executing server-side logic automatically when records are created, updated, deleted, or queried.

The objective is to maintain data consistency, enforce business validations, and automate application behavior.

---

# 2. Business Rule Principles

Synapse Business Rules follow:

## Separation of Responsibilities

Business Rules should handle:

- Validation.
- Automation.
- Data consistency.

Complex processing should be delegated to Script Includes.

---

## Performance Awareness

Business Rules must avoid:

- Heavy processing on user transactions.
- Unnecessary database queries.
- Long-running operations.

---

## Maintainability

Each rule must have:

- Clear name.
- Defined purpose.
- Documented behavior.

---

# 3. Business Rule Categories

Synapse uses the following categories:

```text
Business Rules

├── Validation Rules

├── Automation Rules

├── Data Integrity Rules

├── Execution Rules

└── Audit Rules
```

---

# 4. Integration Business Rules

Table:

```
x_synapse_integration
```

---

# BR001 - Validate Integration Activation

## Purpose

Ensure integrations can only be activated when required configuration exists.

---

## When

```
Before Update
```

---

## Condition

```
Status changes to Active
```

---

## Validation

Required:

- Connector configured.
- Owner defined.
- Version available.

---

## Action

If validation fails:

```
Prevent update

+

Display error message
```

---

# BR002 - Create Integration Version

## Purpose

Automatically create a version record when integration configuration changes.

---

## When

```
After Update
```

---

## Condition

Configuration fields changed.

---

## Action

Create:

```
x_synapse_version
```

with:

- Previous configuration snapshot.
- User responsible.
- Timestamp.

---

# 5. Connector Business Rules

Table:

```
x_synapse_connector
```

---

# BR003 - Validate Endpoint Configuration

## Purpose

Validate connector configuration.

---

## When

```
Before Insert
Before Update
```

---

## Validation

Required:

- Endpoint.
- Connector type.
- Authentication when necessary.

---

# BR004 - Protect Active Connector Changes

## Purpose

Prevent unsafe changes to active connectors.

---

## Rule

Active connectors require:

- Admin role.
- Change tracking.

---

# 6. Mapping Business Rules

Table:

```
x_synapse_mapping
```

---

# BR005 - Validate Mapping Fields

## Purpose

Ensure mappings contain valid information.

---

## Validation

Required:

- Source field.
- Target field.
- Integration reference.

---

# BR006 - Validate Transformation Scripts

## Purpose

Prevent invalid transformation logic.

---

## Action

Before activation:

- Validate script existence.
- Validate syntax.

---

# 7. Execution Business Rules

Table:

```
x_synapse_execution
```

---

# BR007 - Calculate Execution Duration

## Purpose

Automatically calculate execution time.

---

## When

```
Before Update
```

---

## Condition

Status becomes:

```
Completed
or
Failed
```

---

## Calculation

```
Duration = Finished At - Started At
```

---

# BR008 - Create Error Record

## Purpose

Register execution failures.

---

## Condition

Execution status:

```
Failed
```

---

## Action

Create monitoring information.

---

# 8. Payload Business Rules

Table:

```
x_synapse_payload
```

---

# BR009 - Calculate Payload Size

## Purpose

Store payload size automatically.

---

## Action

Calculate:

```
Payload characters

↓

Storage size
```

---

# 9. Audit Business Rules

All critical tables must maintain audit information.

Audited events:

- Configuration changes.
- Status changes.
- Activation.
- Credential updates.

---

# 10. Asynchronous Processing Rules

Heavy operations should use:

- Events.
- Scheduled Jobs.
- Queue processing.

Example:

```text
Record Update

↓

Business Rule

↓

Event

↓

Processing Engine
```

---

# 11. Error Handling

Business Rules must:

- Provide meaningful messages.
- Log technical details.
- Avoid exposing sensitive information.

---

# 12. Performance Guidelines

Avoid:

- Calling external APIs directly.
- Complex loops.
- Multiple GlideRecord queries.

Recommended:

```
Business Rule

↓

Script Include

↓

Service Layer
```

---

# 13. Future Business Rules

Potential additions:

- Approval workflows.
- Integration governance.
- Automated health scoring.
- AI-based recommendations.

---

# 14. Conclusion

Synapse Business Rules provide controlled automation while maintaining performance, security, and upgrade compatibility.

The approach ensures that business logic remains organized and scalable within the ServiceNow platform.