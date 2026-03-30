# Getting Started

## Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Docker](https://www.docker.com/) and Docker Compose

## Run with Docker (Recommended)

```bash
git clone https://github.com/jonathanperis/cpnucleo.git
cd cpnucleo
docker compose up -d
```

Services will be available at:
- **WebClient** (Blazor): http://localhost:5400
- **WebApi** (REST): http://localhost:5100
- **IdentityApi**: http://localhost:5200
- **GrpcServer**: http://localhost:5300
- **Nginx proxy**: http://localhost:9999

## Run Locally

```bash
# Start PostgreSQL
docker compose up db -d

# Run individual services
cd src/WebApi && dotnet run
cd src/IdentityApi && dotnet run
cd src/GrpcServer && dotnet run
cd src/WebClient && dotnet run
```

## Environment Variables

Configure via `.env` file or environment variables. See `compose.override.yaml` for defaults.
