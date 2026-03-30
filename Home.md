# Cpnucleo

**Cpnucleo** is a project management and task tracking system built with .NET 9, demonstrating modern software architecture patterns including Clean Architecture, Domain-Driven Design (DDD), and CQRS with dual implementation strategies (REST + gRPC).

The system manages organizations, projects, assignments, workflows, users, appointments, impediments, and their relationships, providing both a REST API (via FastEndpoints + EF Core) and a gRPC server (via FastEndpoints Remote Messaging + Dapper) for data access.

---

## Quick Links

| Page | Description |
|------|-------------|
| [Architecture](architecture) | Clean Architecture layers, CQRS dual implementation, DDD patterns |
| [Getting Started](getting_started) | Prerequisites, build, run with Docker Compose or locally |
| [Project Structure](project_structure) | Full tree of `src/` and `test/` with descriptions |
| [API Reference](api_reference) | WebApi endpoints, IdentityApi auth, GrpcServer contracts |
| [Database](database) | PostgreSQL setup, EF Core, Dapper, init scripts |
| [Testing](testing) | Architecture tests, unit tests, integration tests |
| [Deployment](deployment) | Docker Compose configs, GitHub Actions CI/CD, NGINX |
| [Technologies](technologies) | Full tech stack table with versions |

---

## Key Features

- **Clean Architecture** with strict layer dependency enforcement (validated by architecture tests)
- **Dual data access**: EF Core for the REST API, Dapper with Unit of Work for the gRPC server
- **FastEndpoints** for both REST endpoints and gRPC-style remote command handling
- **JWT authentication** via the dedicated Identity API
- **Rate limiting** with fixed-window partitioning per IP
- **OpenTelemetry** observability with Application Insights and Grafana LGTM stack
- **NGINX** reverse proxy with load balancing across multiple WebApi instances
- **Docker Compose** configurations for development, default, and production environments
- **AOT/Trim/ExtraOptimize** build options for production-optimized containers
- **Blazor Server + WebAssembly** frontend with MudBlazor UI components
- **Automated CI/CD** with GitHub Actions deploying to Azure Web Apps

---

## Repository

[github.com/jonathanperis/cpnucleo](https://github.com/jonathanperis/cpnucleo)
