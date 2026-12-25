## Documentation

- [Architecture](docs/architecture.md)
- [Database Schema](docs/database.md)
- [API Reference](docs/api.md)
- [Deployment & Runbook](docs/deployment.md)

```mermaid
flowchart LR
  Mobile[Mobile App] --> API[Backend API]
  Web[Admin Web] --> API
  API --> DB[(Database)]
```
