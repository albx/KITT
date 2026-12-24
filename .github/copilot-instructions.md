# KITT repository guidance

KITT is a content-management system for streaming creators. It manages livestreams and blog posts alongside other content, including publishing state and SEO metadata; it also supports content proposals and connected-channel settings.

## Build and test

`LemonBot.slnx` is the main solution; its projects target .NET 10. Run commands from the repository root:

```powershell
dotnet restore LemonBot.slnx
dotnet build LemonBot.slnx --no-restore
dotnet test LemonBot.slnx --no-build
dotnet test tests\KITT.Core.Test\KITT.Core.Test.csproj --filter "FullyQualifiedName~ScheduleStreamingAsync_Should_Add_Streaming_With_Specified_Values"
```

The solution excludes the standalone `LemonBot` and `KITT.Telegram.Functions` projects and the Functions test project; build or test those project files explicitly when changing them. The core tests use xUnit, Moq, and an EF Core InMemory fixture; the CMS API test factory also substitutes an InMemory database. These tests do not establish SQL Server query or migration compatibility.

Run the distributed app with `aspire start --apphost src\KITT.AppHost\KITT.AppHost.csproj`. Local startup requires a container runtime and the AppHost's Entra ID parameters/secrets. Use `aspire start --isolated` when a separate instance is needed. The local seeder applies EF migrations and creates the SQL token-cache table; do not point it at a database that should not be modified.

## Architecture

- `KITT.AppHost` orchestrates SQL Server, Azurite tables, CMS and Proposals APIs, the Blazor web host, and a local-only seeder. Local SQL uses a persistent volume; publish mode uses an external database connection string. `azure.yaml` deploys the AppHost model to Azure Container Apps.
- The Blazor WebAssembly client registers CMS and Proposals clients against the web host's base address. The web host authenticates users with Microsoft Entra ID and forwards `/api/cms/...` and `/api/proposals/...` to the corresponding APIs using service discovery and downstream scopes. When adding an API route, check its client, web-host forwarder, and backend endpoint together.
- Feature APIs define minimal API endpoint groups and scoped `*EndpointsServices`; their shared domain behavior lives in `KITT.Core` commands, models, validators, and `IDatabase` read models. `KittDbContext` uses EF Core SQL Server and its migrations live in `KITT.Core\Migrations`. CMS channel settings are separately stored in Azure Tables, partitioned by user ID.
- `KITT.ServiceDefaults` configures service discovery, HTTP resilience, OpenTelemetry, and health checks. Health endpoints are mapped only in development. Shared service/resource names are defined in `KITT.Services`.

## Repository conventions

- Endpoint groups use typed results and register feature services in the API's `Program.cs`. CMS user-owned data paths obtain the user ID from `ClaimsPrincipal.GetUserId()`; scope reads and mutations to that owner, including Azure Table partition keys. Keep an owner's missing resources indistinguishable from another user's resources.
- Compose database reads with the query extensions in `KITT.Core\ReadModels`; commands modify entities and call `SaveChangesAsync`. For blog post list projections, map entity status to the API enum after materialization because the enum conversion cannot be translated to SQL.
- UI features live in CMS and Proposals Razor class libraries; `KITT.Web.App.Client\Modules.cs` supplies their assemblies to the web host's router. Shared UI components and strings live in `KITT.Web.App.UI`.
- Localized UI strings use paired default and Italian `.resx` files and strongly typed resource classes through `IStringLocalizer<T>`. Keep the resource keys and generated designer metadata consistent when changing labels.
- Both APIs currently register `LocalMessageBus`; the queue-backed implementation is not active. Do not assume changes to queue configuration alone enable delivery.
- CI deployment uses `.github\workflows\azure-dev.yml`; the EF migration script uses `KITT.Core` as the migrations project and `KITT.Support.Seeder` as the startup project. Do not run deployment or apply database migrations as a routine validation step.
