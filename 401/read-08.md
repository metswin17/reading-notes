# Read 08 — Access Control (ACL)

## Role-Based Access Control

1. RBAC assigns permissions based on a user's role. It helps protect sensitive information and prevents unauthorized actions.
2. A possible hierarchy is User (read), Editor (read and update), and Administrator (create, read, update, and delete).
3. I would assign roles to users, associate permissions with each role, and use middleware to check permissions before allowing access to protected routes.

## Authentication and Authorization

1. Authentication verifies who you are. Authorization determines what you are allowed to do.
2. The three primary RBAC rules are role assignment, role authorization, and transaction authorization.
3. RBAC is like an employee access badge that only opens doors the employee is authorized to enter.

## RBAC Tutorial

1. Access rights are associated with roles. Users inherit permissions through their assigned roles.
2. Authorization is applied after successful authentication.
3. RBAC benefits businesses by improving security, simplifying permission management, and reducing unauthorized access.

## Why This Matters

RBAC allows developers to protect application resources while giving users the appropriate level of access.