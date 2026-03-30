# Technologies

## Runtime & Framework

| Technology | Version | Purpose |
|-----------|---------|---------|
| .NET | 9.0 | Runtime and SDK |
| ASP.NET Core | 9.0 | Web framework |
| C# | Latest (via LangVersion) | Programming language |

## Web Frameworks & API

| Technology | Version | Purpose |
|-----------|---------|---------|
| FastEndpoints | 7.0.1 | REST endpoint framework (WebApi, IdentityApi) |
| FastEndpoints.Swagger | 7.0.1 | OpenAPI/Swagger documentation |
| FastEndpoints.Security | 7.0.1 | JWT token generation and validation (IdentityApi) |
| FastEndpoints.Messaging.Remote | 7.0.1 | gRPC-style remote command handling (GrpcServer) |
| FastEndpoints.Messaging.Core | 7.0.1 | Shared command/result contracts (GrpcServer.Contracts) |
| FastEndpoints.Generator | 7.0.1 | Source generator for endpoint discovery |
| FastEndpoints.ClientGen.Kiota | 7.0.1 | API client generation (C#, TypeScript) |
| FastEndpoints.Testing | 7.0.1 | Integration test support |

## Data Access

| Technology | Version | Purpose |
|-----------|---------|---------|
| Entity Framework Core | 9.0.9 | ORM for WebApi and IdentityApi |
| EF Core Design | 9.0.9 | Migration tooling |
| EF Core SQL Server | 9.0.9 | SQL Server provider (referenced) |
| Npgsql | 9.0.4 | PostgreSQL .NET driver |
| Npgsql.EntityFrameworkCore.PostgreSQL | 9.0.4 | EF Core PostgreSQL provider |
| Dapper | 2.1.66 | Micro-ORM for GrpcServer |
| Dapper.AOT | 1.0.48 | Compile-time SQL interception |
| Delta | 6.4.4 | HTTP conditional requests via DB timestamps |
| Microsoft.Data.SqlClient | 6.1.1 | SQL Server client (referenced) |

## Database

| Technology | Version | Purpose |
|-----------|---------|---------|
| PostgreSQL | 16.7 | Primary database |

## Authentication

| Technology | Version | Purpose |
|-----------|---------|---------|
| Microsoft.AspNetCore.Authentication.JwtBearer | 9.0.9 | JWT Bearer authentication middleware |

## Mapping

| Technology | Version | Purpose |
|-----------|---------|---------|
| Riok.Mapperly | 4.2.1 | Compile-time object mapping (source generator) |

## Querying

| Technology | Version | Purpose |
|-----------|---------|---------|
| System.Linq.Dynamic.Core | 1.6.8 | Dynamic LINQ queries |

## Observability & Monitoring

| Technology | Version | Purpose |
|-----------|---------|---------|
| OpenTelemetry.Exporter.Console | 1.13.0 | Console telemetry export |
| OpenTelemetry.Exporter.OpenTelemetryProtocol | 1.13.0 | OTLP telemetry export |
| OpenTelemetry.Extensions.Hosting | 1.13.0 | Host integration |
| OpenTelemetry.Instrumentation.AspNetCore | 1.12.0 | ASP.NET Core instrumentation |
| OpenTelemetry.Instrumentation.Http | 1.12.0 | HTTP client instrumentation |
| OpenTelemetry.Instrumentation.Process | 1.12.0-beta.1 | Process metrics |
| OpenTelemetry.Instrumentation.Runtime | 1.12.0 | .NET runtime metrics |
| Microsoft.ApplicationInsights | 2.23.0 | Azure Application Insights SDK |
| Microsoft.ApplicationInsights.AspNetCore | 2.23.0 | ASP.NET Core Application Insights integration |
| Grafana LGTM | Latest | Observability stack (dev only, via Docker) |

## Frontend

| Technology | Version | Purpose |
|-----------|---------|---------|
| Blazor Server | 9.0 | Server-side interactive rendering |
| Blazor WebAssembly | 9.0 | Client-side interactive rendering |
| Microsoft.AspNetCore.Components.WebAssembly.Server | 9.0.9 | WebAssembly server hosting |
| MudBlazor | 8.13.0 | Material Design UI component library |
| MudBlazor.Translations | 2.6.0 | MudBlazor localization support |

## Testing

| Technology | Version | Purpose |
|-----------|---------|---------|
| xUnit | 2.9.3 | Test framework (Architecture.Tests) |
| xUnit v3 | 3.1.0 | Test framework (Integration.Tests) |
| xUnit Runner | 3.1.5 | Visual Studio test runner |
| NUnit | 4.2.2 | Test framework (Unit.Tests) |
| NUnit3TestAdapter | 4.6.0 | NUnit test adapter |
| NUnit.Analyzers | 4.4.0 | NUnit code analysis |
| NetArchTest.Rules | 1.3.2 | Architecture rule validation |
| FluentAssertions | 8.7.1 | Fluent assertion library |
| FakeItEasy | 8.3.0 | Mocking framework |
| Shouldly | 4.2.1 / 4.3.0 | Assertion library |
| Bogus | 35.6.4 | Fake data generation |
| coverlet.collector | 6.0.2 / 6.0.4 | Code coverage collection |
| Microsoft.NET.Test.Sdk | 17.12.0 / 18.0.0 | .NET test infrastructure |

## Infrastructure & DevOps

| Technology | Version | Purpose |
|-----------|---------|---------|
| Docker | Latest | Containerization |
| Docker Compose | v2 | Multi-container orchestration |
| NGINX | Latest | Reverse proxy and load balancer |
| GitHub Actions | -- | CI/CD pipelines |
| Azure Web Apps | -- | Cloud hosting (production deployment target) |
| Docker Hub | -- | Container image registry |

## Build Optimization

| Feature | Description |
|---------|-------------|
| PublishAot | Native AOT compilation (optional) |
| PublishReadyToRun | ReadyToRun pre-compilation |
| PublishReadyToRunComposite | Composite R2R for better startup |
| InvariantGlobalization | Reduce binary size by removing culture data |
| TrimmerRemoveSymbols | Strip debug symbols |
| Multi-platform | linux/amd64 and linux/arm64/v8 |
