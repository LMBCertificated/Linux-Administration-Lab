# Role Definitions and Permission Validation

## 1. Role Definitions

The system can define different roles according to its operational requirements.

| Role | Permission Scope |
|---|---|
| Guest | Access publicly available resources only. |
| User | Access standard user features. |
| Moderator | Manage content within an assigned scope. |
| Administrator | Manage system configurations and user permissions. |

All role assignments must follow the Principle of Least Privilege.

An Administrator role should not automatically bypass security checks or authorization policies.

---

## 2. Permission Validation

Whenever a user attempts to access a resource or perform an operation, the system must validate the user's permissions.

### Validation Process

1. Retrieve the current user's identity.
2. Verify that the user's identity is valid.
3. Retrieve the roles assigned to the user.
4. Retrieve the permissions associated with those roles.
5. Determine whether the requested operation is authorized.
6. Allow or reject the operation based on the validation result.
7. Record relevant security audit events.

### Validation Flow

```text
       Request
          |
          v
   Authenticate User
          |
          v
    Identity Valid?
       /       \
     No         Yes
     |           |
     v           v
   Deny      Get Roles
                 |
                 v
          Get Permissions
                 |
                 v
          Permission Check
             /       \
           Deny      Allow
            |          |
            v          v
         Reject     Execute
```

**Important:** Permission validation must always be performed on the server side. Hiding or disabling interface elements on the client side is not a substitute for authorization checks.

---

