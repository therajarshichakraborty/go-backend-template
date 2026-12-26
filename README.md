<div align="center">

# Go Clean Architecture Template

**A Docker-first Go API foundation built on Clean Architecture and Domain-Driven Design.**

<p>
<a href="https://go.dev/"><img src="assets/icons/go.svg" width="48" height="48" alt="Go 1.24" title="Go 1.24" /></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://gin-gonic.com/"><img src="assets/icons/gin.svg" width="48" height="48" alt="Gin" title="Gin" /></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://www.postgresql.org/"><img src="assets/icons/postgresql.svg" width="48" height="48" alt="PostgreSQL 15" title="PostgreSQL 15" /></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://redis.io/"><img src="assets/icons/redis.svg" width="48" height="48" alt="Redis 7" title="Redis 7" /></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://docs.docker.com/compose/"><img src="assets/icons/docker.svg" width="48" height="48" alt="Docker Compose" title="Docker Compose" /></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="LICENSE"><img src="assets/icons/license.svg" width="48" height="48" alt="MIT License" title="MIT License" /></a>
</p>

[Quick Start](#quick-start) &nbsp;|&nbsp;
[Architecture](#architecture) &nbsp;|&nbsp;
[Commands](#commands) &nbsp;|&nbsp;
[API](#api-reference) &nbsp;|&nbsp;
[Configuration](#configuration) &nbsp;|&nbsp;
[Deployment](#deployment)

</div>

---

## Overview

This template gives you a clear, layered starting point for Go services. Every task runs inside containers, so development behaves the same on every machine and **no local Go installation is required**.

| Principle | What it means here |
|:--|:--|
| **Dependency rule** | Source dependencies point inward, toward the domain |
| **Framework independence** | Business logic is isolated from routers, drivers and libraries |
| **Testability** | Each layer can be tested on its own |
| **Single responsibility** | Each layer has one clear purpose |

## Quick Start

### Prerequisites

| Tool | Purpose |
|:--|:--|
| [Docker and Docker Compose](https://docs.docker.com/get-docker/) | Runs the application and its services |
| [Task](https://taskfile.dev/installation/) | Runs project commands |

### Run

```bash
git clone <repository-url>
cd go-clean-template
task start
```

`task start` sets up the project and starts it. The setup step copies `.env.example` to `.env` and downloads dependencies.

### Access

| Resource | URL |
|:--|:--|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger/index.html |
| Health check | http://localhost:8080/health |

### Services

| Service | Port | Description |
|:--|:--:|:--|
| **API** | `8080` | Go application with live reload |
| **PostgreSQL** | `5432` | Primary database |
| **Redis** | `6379` | Caching layer |

## Architecture

```mermaid
flowchart TB
    Client([Client]) -->|HTTP| P

    subgraph Service
        P["Presentation<br/>Handlers, routes, middleware"]
        A["Application<br/>Use cases, commands, queries"]
        D["Domain<br/>Entities, rules, events"]
        I["Infrastructure<br/>Persistence, config, logging"]

        P --> A
        A --> D
        I -.->|implements contracts| A
        I -.-> D
    end

    I --> DB[(PostgreSQL)]
    I --> Cache[(Redis)]
```

### Layers

| Layer | Path | Responsibility |
|:--|:--|:--|
| **Domain** | `internal/domain/` | Entities, value objects and business rules. No external dependencies. |
| **Application** | `internal/application/` | Use cases that orchestrate domain objects. Depends only on the domain. |
| **Presentation** | `internal/presentation/` | HTTP handlers, routes, middleware, DTOs and API documentation. |
| **Infrastructure** | `internal/infrastructure/` | Database, configuration, logging and authentication implementations. |
| **Shared** | `internal/shared/` | Error chaining, response formatting and input validation. |

<details>
<summary><strong>View the full project structure</strong></summary>

<br/>

```text
go-clean-template/
├── cmd/api/                  # Application entry point
├── internal/
│   ├── domain/
│   │   ├── example/          # Domain-specific entities
│   │   ├── shared/
│   │   │   ├── events/       # Domain events
│   │   │   ├── values/       # Shared value objects
│   │   │   └── interfaces/   # Domain contracts
│   │   └── services/         # Domain services
│   ├── application/
│   │   ├── example/
│   │   │   ├── commands/     # Command handlers
│   │   │   ├── queries/      # Query handlers
│   │   │   ├── dto/          # Application DTOs
│   │   │   └── interfaces/   # Repository contracts
│   │   ├── common/           # Shared application logic
│   │   └── services/         # Application services
│   ├── presentation/http/
│   │   ├── handlers/         # Request handlers
│   │   ├── middleware/       # CORS, auth, logging
│   │   ├── dto/              # Request and response structures
│   │   ├── routes.go         # API endpoints
│   │   └── server.go         # HTTP server setup
│   ├── infrastructure/
│   │   ├── auth/             # JWT, password hashing
│   │   ├── config/           # Environment and YAML config
│   │   ├── logger/           # Structured logging
│   │   └── persistence/      # Database and repositories
│   └── shared/
│       ├── errors/           # Error handling with cause chaining
│       ├── response/         # HTTP response utilities
│       └── validation/       # Input validation helpers
├── config/                   # Configuration files
├── docs/                     # API documentation
├── build/                    # Dockerfiles
├── deployments/              # Docker Compose and scripts
└── Taskfile.yml              # Task automation
```

</details>

## Tech Stack

| Concern | Technology |
|:--|:--|
| Language | Go 1.24 |
| Router | Chi |
| Database | PostgreSQL 15 |
| Cache | Redis 7 |
| Configuration | Viper |
| Logging | Zap |
| API documentation | Swagger / OpenAPI |
| Containers | Docker and Docker Compose |
| Task runner | Task |
| Live reload | Air |

## Commands

### Development

| Command | Description |
|:--|:--|
| `task setup` | Create `.env` and download dependencies |
| `task start` | Set up and start the development environment |
| `task dev` | Start with live reload |
| `task health` | Check service health |
| `task clean` | Clean everything |

### Quality

| Command | Description |
|:--|:--|
| `task check` | Run format, lint and test |
| `task fmt` | Format Go code |
| `task lint` | Lint with golangci-lint |
| `task test` | Run tests |
| `task test-coverage` | Run tests with coverage |

### Dependencies and Documentation

| Command | Description |
|:--|:--|
| `task deps` | Download and tidy dependencies |
| `task deps-update` | Update dependencies |
| `task swag-gen` | Generate Swagger documentation |

For advanced container operations and troubleshooting, see [DOCKER.md](docs/DOCKER.md).

## API Reference

| Endpoint | Purpose |
|:--|:--|
| `/health` | Detailed health, including dependencies |
| `/heartbeat` | Simple heartbeat |
| `/live` | Container liveness probe |
| `/ready` | Container readiness probe |
| `/system` | System information |

Interactive documentation is available in [Swagger UI](http://localhost:8080/swagger/index.html) while the service is running.

## Configuration

Settings are resolved in the following order, from highest to lowest priority:

| Priority | Source | Use for |
|:--:|:--|:--|
| 1 | Environment variables | Secrets and environment-specific values |
| 2 | `config/config.yaml` | Static behavior such as CORS, rate limiting, Swagger and metrics |
| 3 | Code defaults | Essential fallbacks for critical services |

| File | Role |
|:--|:--|
| `.env.example` | Template for `.env` |
| `.env` | Local and sensitive values |
| `config/config.yaml` | Version-controlled application settings |
| `docker-compose.yml` | Development environment definition |

> [!IMPORTANT]
> Keep sensitive values in environment variables only. Never commit `.env`.

## Live Reload

[Air](https://github.com/air-verse/air) runs inside the development container and rebuilds the application when code changes.

```bash
task dev
```

| Setting in `.air.toml` | Value |
|:--|:--|
| Watched directories | `cmd/`, `internal/`, `config/`, `docs/` |
| File types | `.go`, `.yaml`, `.yml`, `.json` |
| Excluded | Test files, temporary files, build artifacts |
| Build target | `./tmp/main` |

## Testing

All tests run in Docker for consistency across environments.

```bash
task test
task test-coverage
```

## Deployment

```bash
task setup      # Create .env from .env.example
# Edit .env with production values
task start      # Start all services
task health     # Verify services
```

> [!WARNING]
> The default Compose setup is designed for development. Complete the checklist below before exposing the service publicly.

- [ ] Replace `JWT_SECRET`, database passwords and all default credentials
- [ ] Build from a production Dockerfile without live reload
- [ ] Keep PostgreSQL and Redis ports off the public network
- [ ] Terminate TLS at a reverse proxy or load balancer
- [ ] Restrict CORS origins and review rate limits
- [ ] Disable or protect Swagger UI and `/system`
- [ ] Configure database backups and log retention

## Roadmap

- [x] Layered project structure
- [x] Docker-first development workflow
- [x] Health monitoring endpoints
- [x] Swagger documentation
- [ ] Ent ORM integration
- [ ] JWT authentication
- [ ] Business logic and RESTful API

## Contributing

1. Install Docker and Task.
2. Run `task setup`, then `task dev`.
3. Make your changes.
4. Run `task check` before committing.
5. Open a pull request.

## License

Released under the [MIT License](LICENSE).

## Maintainer and Credits

<div align="center">

**Maintained by Rajarshi Chakraborty**

[![GitHub](https://img.shields.io/badge/GitHub-therajarshichakraborty-181717?style=for-the-badge&logo=github)](https://github.com/therajarshichakraborty)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-000000?style=for-the-badge&logo=vercel)](https://rajarshis-portfolio.vercel.app)

Based on the original template by Rajarshi Chakraborty

</div>