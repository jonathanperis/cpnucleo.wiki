# API Reference

## WebApi (REST)

Built with FastEndpoints 7.0. All endpoints follow REST conventions.

### Resources

- **Organizations** — CRUD for organizational units
- **Projects** — Project management within organizations
- **Assignments** — Task/assignment tracking with time management
- **Users** — User management
- **Workflows** — Workflow state management
- **Impediments** — Blocking issue tracking

### Authentication

JWT-based authentication via IdentityApi. Include the token in the `Authorization: Bearer {token}` header.

## GrpcServer

Alternative gRPC-based API using FastEndpoints.Messaging and Dapper for data access. Shares the same domain logic but uses a different data access strategy.

## IdentityApi

Handles user authentication and JWT token issuance.

### Login

```
POST /api/auth/login
```

Returns a JWT token for authenticated API access.
