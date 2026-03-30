# Project Structure

```
cpnucleo/
├── src/
│   ├── Domain/                    # Pure business logic, entities, interfaces
│   ├── Infrastructure/            # EF Core, Dapper, repositories, migrations
│   ├── GrpcServer/                # gRPC API (Dapper-based)
│   ├── GrpcServer.Contracts/      # Shared DTOs for gRPC
│   ├── IdentityApi/               # JWT authentication service
│   ├── WebApi/                    # REST API (FastEndpoints + EF Core)
│   └── WebClient/                 # Blazor WebAssembly SPA
├── test/
│   ├── Domain.Tests/              # Unit tests for business logic
│   ├── Infrastructure.Tests/      # Integration tests
│   └── Architecture.Tests/        # NetArchTest architectural rules
├── compose.yaml                   # Docker orchestration
├── compose.override.yaml          # Dev environment overrides
├── compose.prod.yaml              # Production config
├── nginx.conf                     # Reverse proxy config
├── docker-entrypoint-initdb.d/    # DB initialization scripts
└── cpnucleo.sln
```
