# Synapse UI Design

> Enterprise Integration Suite for ServiceNow

**Document:** User Interface Design  
**Version:** 0.1.0  
**Status:** Draft

---

# 1. Introduction

This document defines the user interface design principles and components for the Synapse Scoped Application.

The objective is to establish a consistent, efficient, and enterprise-oriented user experience inside ServiceNow.

---

# 2. UI Design Principles

The Synapse interface follows:

## Operational First

Users should quickly understand:

- Integration health.
- Current failures.
- Pending actions.
- Execution status.

---

## Role-Based Experience

Different users should have different experiences according to their responsibilities.

---

## Data Visibility

Information should be presented according to user permissions.

---

## Minimal Complexity

Complex technical information should be presented in a simplified way when possible.

---

# 3. User Experience Layers

Synapse provides multiple UI experiences:

```text
Synapse Experience

├── Workspace

├── Administration Forms

├── Configuration Forms

├── Operational Lists

└── Dashboards
```

---

# 4. Synapse Workspace

The primary user experience.

Purpose:

Provide operational visibility and quick actions.

---

## Workspace Layout

```text
+------------------------------------------------+

| Synapse Integration Suite                      |

+------------------------------------------------+

| Health Score | Active Integrations | Failures |

+------------------------------------------------+

| Integration Status                             |

|                                                |

| Execution Timeline                             |

|                                                |

| Recent Errors                                  |

+------------------------------------------------+

```

---

# 5. Workspace Components

## Integration Health Card

Displays:

- Integration name.
- Status.
- Success rate.
- Last execution.

---

## Execution Summary Card

Displays:

- Total executions.
- Completed.
- Failed.
- Processing.

---

## Failure Analysis Card

Displays:

- Critical failures.
- Authentication errors.
- Communication errors.

---

## Quick Actions

Examples:

- Create integration.
- Retry execution.
- View errors.

---

# 6. Integration Form Design

Table:

```
x_synapse_integration
```

---

## Form Sections

```text
Integration Information

|

Connection Configuration

|

Execution Settings

|

Ownership

|

Audit Information
```

---

## Main Fields

Displayed:

- Name.
- Description.
- Direction.
- Source system.
- Target system.
- Owner.
- Status.

---

# 7. Connector Form Design

Table:

```
x_synapse_connector
```

---

Sections:

```text
Connector Information

|

Endpoint Configuration

|

Authentication

|

Advanced Settings
```

---

Fields:

- Connector type.
- Endpoint.
- HTTP method.
- Timeout.
- Authentication.

---

# 8. Execution Form Design

Table:

```
x_synapse_execution
```

---

Sections:

```text
Execution Overview

|

Request Details

|

Response Details

|

Error Information
```

---

Actions:

- Retry execution.
- Replay transaction.
- View payload.

---

# 9. List Design Standards

All lists should provide:

## Default Columns

Examples:

Integration List:

| Column |
|---|
| Name |
| Status |
| Direction |
| Owner |
| Last Execution |

---

Execution List:

| Column |
|---|
| Number |
| Integration |
| Status |
| Started |
| Duration |

---

# 10. Dashboards

Synapse dashboards should provide:

## Executive Dashboard

Metrics:

- Total integrations.
- Overall success rate.
- Critical failures.

---

## Operations Dashboard

Metrics:

- Queue size.
- Failed executions.
- Processing time.

---

## Technical Dashboard

Metrics:

- API response time.
- Connector errors.
- Authentication issues.

---

# 11. UI Security

The interface must respect:

- Roles.
- ACLs.
- Record permissions.
- Domain separation.

---

# 12. Responsive Design

Workspace components should support:

- Desktop.
- Tablet.
- Different screen resolutions.

---

# 13. Future UI Capabilities

Future versions may include:

- AI assistant.
- Visual integration designer.
- Drag-and-drop mapping.
- Integration topology visualization.

---

# 14. Conclusion

The Synapse UI design provides an enterprise-grade user experience focused on operational visibility, usability, and secure administration.

The interface enables different user profiles to efficiently manage enterprise integrations.