# Permission Model, Roles, and Categories

## 1. Permission Model

The system adopts Role-Based Access Control (RBAC) as its primary permission model.

RBAC establishes relationships between users, roles, and permissions instead of assigning individual permissions directly to every user.

### 1.1 Core Components

| Component | Description |
|---|---|
| User | An entity that accesses the system. |
| Role | A collection of permissions assigned to users. |
| Permission | An authorization to perform a specific operation. |
| Resource | An object or service to which permissions apply. |

### 1.2 Relationships

```text
User
  |
  | Assigned Roles
  v
Role
  |
  | Granted Permissions
  v
Permission
  |
  | Applies To
  v
Resource
```

A user can have multiple roles, and a role can contain multiple permissions.

---

## 2. Permission Categories

System permissions are categorized according to the operations they authorize.

| Permission | Identifier | Description |
|---|---|---|
| Read | READ | View resources and related information. |
| Create | CREATE | Create new resources. |
| Update | UPDATE | Modify existing resources. |
| Delete | DELETE | Remove existing resources. |
| Manage | MANAGE | Manage resources and their configurations. |

Permissions should be granular enough to avoid granting unnecessary access through overly broad privileges.

---

