# GEMINI.md - LogiTrack

## 🚚 Project Overview

**LogiTrack** is a .NET 10 event-driven microservices demo application designed as a transport and tracking logistics visibility platform. It demonstrates modern backend architecture using C#, REST APIs, RabbitMQ event messaging, Entity Framework Core with MySQL, containerization (Docker & Kubernetes), and centralized logging (Elasticsearch, Kibana, Filebeat).

### Main Technologies & Frameworks
- **Language & Runtime:** C# / .NET 10
- **Web & API:** ASP.NET Core Web API with Swagger/OpenAPI
- **Data & ORM:** Entity Framework Core (MySQL provider) with Polly resilience policies
- **Messaging & Event-Driven Architecture:** RabbitMQ (`rabbitmq:3-management`)
- **Logging & Monitoring:** Elastic Stack (Elasticsearch 8.11, Kibana 8.11, Filebeat 8.11)
- **Containerization & Orchestration:** Docker Compose & Kubernetes (`k8s/` manifests)
- **Testing:** xUnit, Moq

### Architecture & Service Structure

```
LogiTrack/
├── src/
│   ├── TransportService/
│   │   ├── TransportService.Api/            # ASP.NET Core REST API for Transport Management
│   │   ├── TransportService.Domain/         # Core Domain Models & Entities (e.g., Transport)
│   │   └── TransportService.Infrastructure/ # EF Core AppDbContext, Repositories, RabbitMQ Publisher
│   ├── TrackingService/
│   │   └── TrackingService.Worker/          # Background worker consuming transport events
│   ├── NotificationService/
│   │   └── NotificationService.Api/         # Background worker simulating notifications
│   └── shared/
│       ├── contracts/                       # Shared DTOs, Commands, and Events
│       └── messaging/                       # Shared RabbitMQ messaging abstractions & helpers
├── tests/
│   └── Test/                                # Unit tests (xUnit, Moq) for API controllers & services
├── Dockerfiles/                             # Containerization definitions per service
├── k8s/                                     # Kubernetes manifests (deployments, statefulsets, services)
└── docker-compose.yml                       # Multi-container local orchestration
```

---

## 🛠️ Building and Running

### Prerequisites
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Docker Desktop](https://www.docker.com/) & Docker Compose

### Command Reference

#### 🔹 Building & Restoring
Restore NuGet dependencies:
```bash
dotnet restore LogiTrack.sln
```

Build the entire solution:
```bash
dotnet build LogiTrack.sln --configuration Release
```

#### 🔹 Running Tests
Execute all unit tests:
```bash
dotnet test LogiTrack.sln
```

Run tests with code coverage collection:
```bash
dotnet test LogiTrack.sln --collect:"XPlat Code Coverage"
```

#### 🔹 Running via Docker Compose (Recommended for Full Stack)
Start all infrastructure (MySQL, RabbitMQ, Elastic Stack) and microservices:
```bash
docker-compose up --build
```
- **Transport API Swagger UI:** http://localhost:5001 (or http://localhost:8000/swagger depending on mapping)
- **RabbitMQ Management Console:** http://localhost:15672 (Credentials: `guest` / `guest`)
- **Kibana Dashboard:** http://localhost:5601

#### 🔹 Running Microservices Locally
To run services individually for debugging:

1. Start required infrastructure services (MySQL & RabbitMQ):
   ```bash
   docker-compose up mysql rabbitmq
   ```
2. Run **TransportService.Api**:
   ```bash
   dotnet run --project src/TransportService/TransportService.Api/TransportService.Api.csproj
   ```
3. Run **TrackingService.Worker**:
   ```bash
   dotnet run --project src/TrackingService/TrackingService.Worker/TrackingService.Worker.csproj
   ```
4. Run **NotificationService.Api**:
   ```bash
   dotnet run --project src/NotificationService/NotificationService.Api/NotificationService.Api.csproj
   ```

---

## 📐 Development Conventions & Coding Standards

### C# & .NET Guidelines
- Use modern C# 12 / .NET 10 language features (file-scoped namespaces, top-level statements, primary constructors where applicable, record types for DTOs and events).
- Follow clean architecture boundaries: Keep domain logic in `Domain`, data access and message publishing in `Infrastructure`, and HTTP concerns in `Api`.

### Architecture Patterns
- **Repository & Unit of Work:** Use `ITransportRepository` and `IUnitOfWork` abstractions for data persistence.
- **Event-Driven Messaging:** Decouple services using asynchronous domain events published over RabbitMQ topics/exchanges.
- **Resilience:** Wrap database connectivity and external network calls with retry policies (e.g., Polly policy in `Program.cs`).

### Testing Practices
- Place unit test classes under `tests/Test/`.
- Use **xUnit** as the testing framework and **Moq** for mocking repository and messaging interfaces (`ITransportRepository`, `IUnitOfWork`, `IEventPublisher`).
- Write unit tests for new controller endpoints and business service methods.

### GitHub Actions & CI
- Workflow defined in `.github/workflows/ci.yml`.
- Triggers on push and PR to `main`.
- Performs restore, build, xUnit execution, and builds Docker images for GHCR.
