# Database

## PostgreSQL

The project uses PostgreSQL 16.7 with two parallel data access strategies:

### Entity Framework Core 9 (WebApi)

- Code-first migrations
- LINQ-based queries
- Unit of Work pattern
- Automatic change tracking

### Dapper 2.1 + Dapper.AOT (GrpcServer)

- Raw SQL with source-generated mappers
- AOT-compatible
- Higher performance for read-heavy workloads

## Schema Initialization

Database is initialized via scripts in `docker-entrypoint-initdb.d/`.

## Connection

Configured via Npgsql 9.0 with connection pooling.
