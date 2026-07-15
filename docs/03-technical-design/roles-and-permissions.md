# Synapse Roles and Permissions

> Enterprise Integration Suite for ServiceNow

**Document:** Roles and Permissions  
**Version:** 0.1.0  
**Status:** Draft

---

# 1. Introduction

This document defines the security model of the Synapse Scoped Application.

The objective is to establish roles, responsibilities, access boundaries, and permission rules required to operate the platform securely.

Synapse follows the ServiceNow Role-Based Access Control (RBAC) model.

---

# 2. Security Model Principles

The security model follows:

## Least Privilege

Users receive only the permissions required for their responsibilities.

---

## Separation of Responsibilities

Configuration, development, operation, and auditing activities must be separated.

---

## Controlled Administration

Administrative capabilities must be restricted.

---

# 3. Role Hierarchy

High-level model:

```text
x_synapse.admin

        |

        |

x_synapse.architect

        |

        |

x_synapse.developer

        |

        |

x_synapse.operator

        |

        |

x_synapse.viewer
```

---

# 4. Application Roles

---

# 4.1 Administrator Role

Technical name:

```
x_synapse.admin
```

Purpose:

Complete administration of the Synapse application.

---

## Responsibilities

- Manage application configuration.
- Manage users and permissions.
- Configure global settings.
- Manage integrations.
- Access all records.

---

## Permissions

| Resource | Access |
|---|---|
| Integrations | Create / Read / Update / Delete |
| Connectors | Create / Read / Update / Delete |
| Mappings | Create / Read / Update / Delete |
| Executions | Read / Retry |
| Payloads | Full Access |
| Security Settings | Full Access |

---

# 4.2 Solution Architect Role

Technical name:

```
x_synapse.architect
```

Purpose:

Design and govern integration architecture.

---

## Responsibilities

- Create integration designs.
- Review mappings.
- Approve architecture changes.
- Analyze execution behavior.

---

## Permissions

| Resource | Access |
|---|---|
| Integrations | Create / Read / Update |
| Connectors | Read |
| Mappings | Create / Read / Update |
| Executions | Read |
| Payloads | Limited Read |

---

# 4.3 Developer Role

Technical name:

```
x_synapse.developer
```

Purpose:

Develop and maintain integrations.

---

## Responsibilities

- Configure mappings.
- Create transformations.
- Develop extensions.
- Test integrations.

---

## Permissions

| Resource | Access |
|---|---|
| Integrations | Read / Update |
| Connectors | Create / Update |
| Mappings | Create / Update |
| Scripts | Create / Update |
| Executions | Read |

---

# 4.4 Operator Role

Technical name:

```
x_synapse.operator
```

Purpose:

Operate integrations in production.

---

## Responsibilities

- Monitor executions.
- Analyze failures.
- Retry transactions.
- Validate integration health.

---

## Permissions

| Resource | Access |
|---|---|
| Integrations | Read |
| Executions | Read / Retry |
| Payloads | Read |
| Dashboards | Read |

---

# 4.5 Viewer Role

Technical name:

```
x_synapse.viewer
```

Purpose:

Read-only visibility.

---

## Responsibilities

- View integration status.
- Access reports.
- Monitor dashboards.

---

## Permissions

| Resource | Access |
|---|---|
| Integrations | Read |
| Executions | Read |
| Dashboards | Read |

---

# 5. Permission Matrix

| Capability | Admin | Architect | Developer | Operator | Viewer |
|---|---|---|---|---|---|
| Manage integrations | ✓ | ✓ | Limited | - | - |
| Configure connectors | ✓ | Read | ✓ | - | - |
| Configure mappings | ✓ | ✓ | ✓ | - | - |
| Execute integrations | ✓ | ✓ | ✓ | ✓ | - |
| Retry executions | ✓ | - | - | ✓ | - |
| View payloads | ✓ | Limited | Limited | ✓ | - |
| Manage security | ✓ | - | - | - | - |
| View dashboards | ✓ | ✓ | ✓ | ✓ | ✓ |

---

# 6. ACL Strategy

All Synapse tables must implement ACL controls.

Example:

```text
Table ACL

+

Role Validation

+

Record Restrictions

+

Field Protection
```

---

# 7. Sensitive Data Protection

Sensitive information:

- Credentials.
- Authentication data.
- Payload content.
- Tokens.

Rules:

- Restricted to authorized roles.
- Never exposed to viewers.
- Audited when accessed.

---

# 8. Domain Separation Support

Synapse supports two models.

---

## Without Domain Separation

Access controlled by:

- Roles.
- Ownership.
- Application permissions.

---

## With Domain Separation

Access controlled by:

- Domain.
- Role.
- Record visibility.

---

# 9. Customer Isolation

For managed service scenarios:

Optional field:

```
customer_account
```

Purpose:

Associate records with specific organizations.

---

# 10. Security Auditing

Audited actions:

- Role changes.
- Configuration changes.
- Credential updates.
- Integration activation.
- Manual execution.

---

# 11. Future Security Extensions

Possible future capabilities:

- Approval-based configuration changes.
- Privileged access management.
- Integration security scoring.
- Advanced compliance reporting.

---

# 12. Conclusion

The Synapse security model provides a structured RBAC approach aligned with ServiceNow standards.

The role separation ensures operational efficiency while maintaining enterprise security requirements.