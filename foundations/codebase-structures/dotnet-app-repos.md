# .NET and C# Application Codebases (`dotnet` CLI)

Modern .NET (`.NET 8 LTS` and newer) is cross-platform and runs natively on Linux containers. Like Java, .NET distinguishes sharply between the **SDK** (needed to restore, compile, test, and publish) and the **Runtime** (needed to run the published `.dll` bundle in production).

---

## 1. Standard .NET Repository Anatomy

```text
dotnet-api/
├── MyService.sln           # Solution file grouping one or more projects
├── src/
│   └── MyService.Api/
│       ├── MyService.Api.csproj   # Target framework (.NET 8) and NuGet dependencies
│       ├── Program.cs             # Entry point and middleware/routing setup
│       ├── appsettings.json       # Base config (overridden via env vars in prod)
│       ├── bin/                   # GENERATED compiled binaries (gitignored)
│       └── obj/                   # GENERATED intermediate build files (gitignored)
└── tests/
    └── MyService.Tests/
        └── MyService.Tests.csproj # xUnit / NUnit test project
```

---

## 2. Build Lifecycle: Restore, Build, Test, Publish

The unified `dotnet` CLI handles NuGet package restore, compilation, testing, and release packaging:

```bash
# 1. Restore NuGet packages defined in .csproj
dotnet restore

# 2. Compile in Release mode
dotnet build -c Release --no-restore

# 3. Run unit tests
dotnet test -c Release --no-build

# 4. Produce the deployable runtime bundle in ./publish/
dotnet publish src/MyService.Api/MyService.Api.csproj -c Release -o ./publish --no-build

# 5. Run the published artifact (requires only the ASP.NET runtime, NOT the SDK)
dotnet ./publish/MyService.Api.dll
```

> [!WARNING]
> Never use `dotnet run` inside a production container or remote server. `dotnet run` requires the full SDK and raw source code and recompiles at startup. Production deployments must run `dotnet <App>.dll` against the output of `dotnet publish`.

---

## 3. What Goes Into a Production Dockerfile

```dockerfile
# Stage 1: Full .NET SDK for restore, test, and publish
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS builder
WORKDIR /src
COPY src/MyService.Api/MyService.Api.csproj src/MyService.Api/
RUN dotnet restore src/MyService.Api/MyService.Api.csproj
COPY . .
RUN dotnet publish src/MyService.Api/MyService.Api.csproj -c Release -o /app/publish --no-restore

# Stage 2: Minimal ASP.NET Core runtime only (no SDK, no source code)
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=builder /app/publish .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "MyService.Api.dll"]
```

In .NET 8+, official container images default to port `8080` and include a built-in non-root `$APP_UID` user.
