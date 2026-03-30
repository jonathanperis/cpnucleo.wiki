# Deployment

## Docker Compose

### Development

```bash
docker compose up -d
```

Uses `compose.yaml` + `compose.override.yaml` with development settings.

### Production

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

## CI/CD

### Build Check (`build-check.yml`)
- Triggered on pull requests
- Builds and runs all tests

### Release (`main-release.yml`)
- Triggered on push to main
- Builds, tests, and deploys

## Nginx

Reverse proxy configuration in `nginx.conf` routes traffic to the appropriate microservice.
