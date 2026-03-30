# Architecture

## Clean Architecture

```
┌────────────────────────────────────────────────┐
│                 Presentation                    │
│  WebApi · IdentityApi · GrpcServer · WebClient │
├────────────────────────────────────────────────┤
│               Infrastructure                    │
│      EF Core · Dapper · Repositories           │
├────────────────────────────────────────────────┤
│                   Domain                        │
│    Entities · Interfaces · Business Rules       │
└────────────────────────────────────────────────┘
```

## CQRS Dual Implementation

The project demonstrates CQRS through two parallel API implementations:

| | REST (WebApi) | gRPC (GrpcServer) |
|---|---|---|
| Framework | FastEndpoints 7.0 | FastEndpoints.Messaging |
| ORM | Entity Framework Core 9 | Dapper 2.1 + Dapper.AOT |
| Use Case | Standard web clients | Service-to-service |

## DDD Patterns

- Rich domain models with encapsulated behavior
- Repository pattern with Unit of Work
- Domain entities in a pure, dependency-free Domain project

## Microservices

```
┌──────────┐  ┌──────────────┐  ┌────────────┐
│ WebClient│──│    Nginx     │──│   WebApi   │
│  (5400)  │  │   (9999)     │  │(5100/5111) │
└──────────┘  └──────────────┘  └─────┬──────┘
                                       │
              ┌──────────────┐  ┌─────┴──────┐
              │ IdentityApi  │  │ GrpcServer │
              │   (5200)     │  │(5300/5301) │
              └──────────────┘  └─────┬──────┘
                                       │
                                ┌─────┴──────┐
                                │ PostgreSQL │
                                │   (5432)   │
                                └────────────┘
```
