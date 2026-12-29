# Couply

Couply is a mobile app that helps two partners organize their shared life: tasks, calendar, trips, expenses and memories. Each person also has a private space and decides what to share.

## Status

The project is in its first phase. The repository currently contains the solution structure, a health check and the project documentation. The [roadmap](docs/roadmap.md) shows what comes next.

## Technology

- **Server:** ASP.NET Core on .NET 11, built as a modular monolith
- **Database:** PostgreSQL with EF Core *(planned)*
- **Mobile app:** .NET MAUI, Android first *(planned)*

## Getting started

Install the [.NET 11 SDK](https://dotnet.microsoft.com/download/dotnet/11.0), then run:

```bash
cd server
dotnet run --project src/Couply.API --launch-profile http
```

The API runs on http://localhost:5289. Open http://localhost:5289/health to check that it works.

## Documentation

- [Requirements](docs/requirements.md): features and business rules
- [Architecture](docs/architecture.md): layers, modules and access rules
- [Roadmap](docs/roadmap.md): phases and current work
- [Decisions](docs/decisions/README.md): technical and product decisions with their reasons
- [Flows](docs/flows/): sequence diagrams of the main use cases
