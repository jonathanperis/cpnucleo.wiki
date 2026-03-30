# Testing

## Test Projects

| Project | Type | Focus |
|---|---|---|
| Domain.Tests | Unit tests | Business logic, entities, validation |
| Infrastructure.Tests | Integration tests | EF Core queries, repositories |
| Architecture.Tests | Architecture tests | Layer dependency rules |

## Frameworks

| Framework | Purpose |
|---|---|
| xUnit | Test runner |
| Moq | Mocking |
| FluentAssertions | Readable assertions |
| NetArchTest | Architecture rule validation |
| Alba | ASP.NET Core integration testing |
| Bogus | Fake data generation |

## Running Tests

```bash
dotnet test
```

## Architecture Tests

NetArchTest enforces Clean Architecture rules — e.g., Domain has no dependencies on Infrastructure or Presentation layers.
