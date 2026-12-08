# EasyNetQ.Scheduler

[![CI](https://github.com/EasyNetQ/EasyNetQ.Scheduler/actions/workflows/ci.yml/badge.svg)](https://github.com/EasyNetQ/EasyNetQ.Scheduler/actions/workflows/ci.yml)

Schedules [EasyNetQ](https://github.com/EasyNetQ/EasyNetQ) messages using external persistence, for cases the broker-based
schedulers (dead-letter + TTL, delayed exchange) don't cover, such as cancelling a scheduled message.

| Project | Description |
|---|---|
| `EasyNetQ.ExternalScheduler` | Client library: `IScheduler` that sends `ScheduleMe`/`UnscheduleMe` messages to the scheduler service |
| `EasyNetQ.Scheduler` | Scheduler service backed by SQL Server or PostgreSQL (scripts in `DatabaseScripts/`) |
| `EasyNetQ.Scheduler.Mongo` | Scheduler service backed by MongoDB |

## Build & test

```bash
docker compose up -d mongodb
dotnet build Source/EasyNetQ.slnx
dotnet test Source/EasyNetQ.slnx
```

## Release

Push a `MAJOR.MINOR.PATCH` tag; CI packs and publishes to NuGet. Versions come from git tags (MinVer).

## License

MIT, see [licence.txt](licence.txt).
