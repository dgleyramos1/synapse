# Synapse Application Scope

> Enterprise Integration Suite for ServiceNow

**Document:** Application Scope  
**Version:** 0.1.0  
**Status:** Draft

---

# 1. Introduction

This document defines the scope strategy of the Synapse Scoped Application.

The objective is to establish application boundaries, namespace rules, protected components, extension points, and compatibility requirements for ServiceNow Store distribution.

---

# 2. Scoped Application Identity

## Application Name

```
Synapse
```

## Application Type

```
Scoped Application
```

## Scope Name

```
x_synapse
```

## Application Purpose

Enterprise Integration Suite for managing, executing, monitoring, and governing integrations inside ServiceNow.

---

# 3. Scope Objectives

The application scope provides:

- Namespace isolation.
- Protection against conflicts.
- Controlled access.
- Upgrade compatibility.
- Store certification readiness.

---

# 4. Namespace Strategy

All Synapse artifacts must use the application prefix.

Examples:

## Tables

```
x_synapse_integration
x_synapse_connector
x_synapse_execution
```

---

## Script Includes

```
SynapseIntegrationService
SynapseExecutionEngine
SynapseConnectorResolver
```

---

## APIs

Example:

```
/api/x_synapse/v1/
```

---

# 5. Application Boundary

The Synapse application owns:

```text
Synapse Scope

├── Configuration Tables

├── Processing Logic

├── Security Rules

├── APIs

├── User Interface

├── Scheduled Processing

└── Monitoring Components
```

---

# 6. Protected Components

The following components must be protected:

## Core Tables

Examples:

- Integration definitions
- Connector framework
- Execution engine

---

## Core Scripts

Examples:

- Processing engine
- Authentication resolver
- Mapping engine

---

## Security Components

Examples:

- Base roles
- ACL definitions
- Application permissions

---

# 7. Customer Configuration Separation

Customer-specific configurations must not modify application artifacts.

Example:

Correct:

```text
Synapse Application

+

Customer Integration Records
```

Incorrect:

```text
Customer modifies Synapse Core Scripts
```

---

# 8. Extension Model

Extensions must happen through supported mechanisms.

Supported:

- Custom tables
- Extension records
- Script extension points
- Custom connectors
- Custom providers

---

# 9. Cross-Scope Access

Cross-scope access must be controlled.

Rules:

- Explicit approval required.
- Access must follow least privilege.
- Sensitive components must remain protected.

---

# 10. Store Certification Considerations

The scope design must support:

- Application certification.
- Automated validation.
- Security review.
- Upgrade testing.

---

# 11. Upgrade Compatibility

Application upgrades must preserve:

- Customer records.
- Custom configurations.
- Extension modules.
- Historical executions.

---

# 12. Version Strategy

The application version follows semantic versioning.

Format:

```
MAJOR.MINOR.PATCH
```

Examples:

```
1.0.0
1.1.0
1.1.1
```

---

# 13. Release Types

## Major Release

Contains:

- New capabilities.
- Architectural changes.
- Possible breaking changes.

Example:

```
2.0.0
```

---

## Minor Release

Contains:

- New features.
- Enhancements.
- Compatible changes.

Example:

```
1.5.0
```

---

## Patch Release

Contains:

- Bug fixes.
- Security corrections.
- Small improvements.

Example:

```
1.5.1
```

---

# 14. Application Dependencies

Initial dependencies:

| Dependency | Purpose |
|---|---|
| ServiceNow Platform | Runtime environment |
| App Engine | Application framework |
| REST Framework | Integration communication |
| OAuth Framework | Authentication |

---

# 15. Future Dependencies

Potential future dependencies:

- IntegrationHub
- MID Server
- ServiceNow AI capabilities
- External analytics platforms

---

# 16. Conclusion

The Synapse application scope strategy establishes a secure and scalable foundation for a commercial ServiceNow application.

The approach protects core functionality while enabling customer customization and future ecosystem growth.