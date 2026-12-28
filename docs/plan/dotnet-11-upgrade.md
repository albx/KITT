# Upgrade LemonBot.slnx to .NET 11

## Objective and agreed boundaries

Upgrade every one of the 21 projects in `LemonBot.slnx` from `net10.0` to `net11.0`, including framework packages, CI, and deployment tooling. Preserve application behavior, authentication, localization, database intent, and Aspire resource wiring.

- Include only projects already listed in `LemonBot.slnx`.
- Exclude the five repository projects outside the solution: `KITT.Telegram.Functions`, `KITT.Telegram.Functions.Test`, `LemonBot`, `LemonBot.Clients`, and `LemonBot.Commands`. Do not add them to the solution or modify their framework targets.
- Require all 21 included projects to support .NET 11. Report any unsupported dependency/tool/platform as a blocker; do not silently retain an older target framework.
- Use an installed .NET 11 SDK without adding `global.json`. CI explicitly selects the `11.0.x` SDK line.
- Upgrade Microsoft framework packages to stable compatible releases. Retain compatible third-party versions unless an upgrade is necessary for .NET 11.
- Retain Aspire 17.0.2 and legacy `AddProject` wiring unless it blocks the migration. A Project v2/API migration requires a separate explicit plan and approval.
- Validate deployment artifacts locally/in CI; do not provision resources, deploy to Azure, push images, or run migrations against a live database as an implicit check.

## Current state and evidence

- All 21 solution projects target `net11.0`. The other five source/test projects remain on `net8.0`.
- SDK `11.0.101` and runtime `11.0.1` are installed locally. No repository `global.json`, central package manifest, or Directory.Build files were discovered.
- `KITT.AppHost` uses `Aspire.AppHost.Sdk/17.0.2`; first-party Aspire integrations and `aspire.config.json` also use 17.0.2.
- The AppHost orchestrates CMS API, Proposals API, the Blazor web application, and a local-only seeder. It publishes the three application services to Azure Container Apps.
- ASP.NET Core and EF Core references mostly use `10.0.12`; Hosting references use `10.0.15`. ServiceDiscovery, Http.Resilience, and ServiceDiscovery.Yarp use `10.10.0`.
- NuGet currently publishes stable `11.0.1` for EF Core, ASP.NET Core WebAssembly, Hosting.Abstractions, and EF Design, and `11.1.0` for ServiceDiscovery, Http.Resilience, and ServiceDiscovery.Yarp. Recheck individual package IDs when implementing; independent release families must not be mechanically assigned the same version.
- `.github\workflows\azure-dev.yml` selects the `11.0.x` SDK and pins `dotnet-ef` 11.0.1. `.github\workflows\code-analysis.yml` selects `11.0.x`, uses setup-dotnet v4 and CodeQL v3, and explicitly restores/builds the solution.
- `azure.yaml` delegates deployment to the AppHost; no repository Dockerfiles were discovered. `docs\deploy-instructions.md` and `README.md` contain .NET 11 SDK/container prerequisites.
- The web host explicitly configures `UseAntiforgery`, OpenID Connect, downstream API token acquisition, distributed SQL token caching, WebAssembly interactivity, and service-discovery forwarding.
- Both APIs use `AddValidation`, `AddOpenApi`, and development OpenAPI endpoints. The seeder calls `Database.MigrateAsync`; EF Core uses SQL Server. Existing tests use the EF InMemory provider and API test hosting.
- The working tree was clean during planning. Recheck before implementation and preserve any subsequently introduced user changes.

## Implementation steps

### 1. Capture baseline and dependency compatibility

1. Confirm solution membership, worktree changes, and selected `dotnet --version`; require an 11.0 SDK for migration validation without introducing an SDK pin.
2. Run baseline solution restore/build and the two executable test projects before changing targets. Record existing warnings and failures independently from migration regressions.
3. Inventory direct and transitive dependencies of the 21 projects. Verify published stable versions and framework compatibility for Microsoft packages, Aspire 17.0.2, AzureKeyVaultEmulator, CommunityToolkit Aspire SQL extensions, Fluent UI/community components, BlazorMarkdownEditor, MinimalApis.Extensions, identity libraries, OpenTelemetry, and test tooling.
4. Use each package's own release numbering. Do not assign version 11 to Aspire, Azure SDKs, Microsoft.Identity.Web, Fluent UI, Microsoft.NET.Test.Sdk, xUnit, or coverage tooling merely because the target framework is .NET 11.
5. Establish whether Aspire's existing SDK and container publishing support `net11.0`. Report an actual unsupported capability as a blocker rather than suppressing errors or silently redesigning the AppHost.

#### Step 1 baseline (2026-12-24)

- The working tree was clean; the solution contains 21 projects and selects SDK `11.0.101`. Baseline restore and build succeeded with 45 build warnings, including NuGet vulnerability advisories, nullable warnings, and Aspire SDK/`AddProject` deprecations.
- Core tests: 111 passed, 2 skipped. The CMS API test project exited successfully but discovered no tests; it provides no behavioral coverage yet.
- Captured direct and transitive package inventories and full baseline logs in the session artifacts. Stable updates available for framework-aligned ASP.NET Core/EF Core packages are `11.0.1`; Http.Resilience and ServiceDiscovery packages have `11.1.0`. Recheck package versions during implementation.
- Existing third-party assets include .NET 8/9/10 or .NET Standard targets. The current Aspire AppHost package includes a `net11.0` asset. An isolated copy of all 21 projects, retargeted to `net11.0` without updating package references, restored and built successfully, and its core tests also passed (111 passed, 2 skipped). This establishes restore/build compatibility only, not behavioral compatibility with the planned package upgrades.
- Aspire `17.0.2` enumerated the isolated .NET 11 AppHost's Azure publishing pipeline. No pipeline steps, container builds, runtime smoke tests, or deployments were executed, so publishing and runtime compatibility remain to be verified in step 6.
- The installed `azd` is `1.22.5` and reports a newer release; its suitability for this AppHost remains unverified. No unsupported dependency has been established from the checks so far.

### 2. Retarget the 21 solution projects

Change only `TargetFramework` to `net11.0` in the following project groups, preserving current SDKs, project references, resource-generation metadata, and other properties:

| Group | Projects |
| --- | --- |
| Hosting/services | KITT.AppHost, KITT.ServiceDefaults, KITT.Services |
| Core/shared UI/web | KITT.Core, KITT.Telegram.Messages, KITT.Web.App.UI, KITT.Web.App.Client, KITT.Web.App, KITT.Web.Models, KITT.Web.Shared |
| CMS | KITT.Cms.Settings, KITT.Cms.Web.Api, KITT.Cms.Web.App, KITT.Cms.Web.Models |
| Proposals | KITT.Proposals.Web.Api, KITT.Proposals.Web.App, KITT.Proposals.Web.Models |
| Support | KITT.Support.Seeder |
| Tests | KITT.Cms.Web.Api.Test, KITT.Core.Test, KITT.Web.Testing |

Keep the source/test projects outside the solution untouched.

#### Step 2 results

- The 21 projects in `LemonBot.slnx` are retargeted to `net11.0`.
- The five excluded projects remain on `net8.0` and no project was added to the solution.
- No `global.json` was added.

### 3. Align framework-dependent packages and EF tooling

1. Upgrade referenced `Microsoft.AspNetCore.*`, framework-aligned `Microsoft.Extensions.*`, and `Microsoft.EntityFrameworkCore.*` packages to the latest available stable .NET 11-compatible releases within their release families.
2. Keep EF runtime, SqlServer, InMemory, Design, Tools, and `dotnet-ef` on the same stable EF 11 release. Preserve the existing explicit Design reference in the seeder; EF 11 Tools no longer supplies it transitively.
3. Upgrade Http.Resilience, ServiceDiscovery, and ServiceDiscovery.Yarp coherently using their own published versions.
4. Resolve new package downgrade conflicts through relevant direct references; do not suppress NU1605 or broadly upgrade unrelated packages.
5. Preserve third-party versions that work on .NET 11. If a necessary third-party upgrade changes behavior, document the exact compatibility fix and add focused regression tests.

#### Step 3 results

- Updated solution-scoped ASP.NET Core and EF Core package references, including test providers and hosting packages, to `11.0.1`. EF Core runtime, SQL Server, InMemory, Design, and Tools are aligned at `11.0.1`; Http.Resilience, ServiceDiscovery, and ServiceDiscovery.Yarp are aligned at `11.1.0`.
- Removed `Microsoft.Extensions.Logging.Abstractions`, `Microsoft.Extensions.Options`, and `Microsoft.Extensions.Hosting.Abstractions` references after .NET 11 restore reported NU1510; all projects still compile with the framework-provided assemblies.
- Updated the installed global `dotnet-ef` tool from `10.0.7` to `11.0.1`.
- Restore and Release solution build succeeded with no errors. The build reports 24 warnings: existing Aspire SDK deprecation and NuGet vulnerability advisories for transitive packages including Microsoft.Bcl.Cryptography, Microsoft.Identity.Web, System.Security.Cryptography.Pkcs/Xml, and YamlDotNet. No NU1510 or package downgrade warnings remain.
- Core tests: 111 passed, 2 skipped. The CMS API test project still discovers no tests.
- Remaining .NET 9 package references are confined to the five projects excluded from `LemonBot.slnx`; they were left unchanged.

### 4. Address only applicable runtime/API compatibility changes

1. Review official .NET 11, ASP.NET Core 11, and EF Core 11 breaking changes against actual code usage.
2. Preserve existing token-based antiforgery and authentication configuration. Test its coexistence with .NET 11 automatic CSRF protection, including same-origin forms, cross-origin rejection, sign-in callbacks, and bearer-authenticated API requests. Do not weaken checks or adopt optional new defaults as part of this upgrade.
3. Verify Blazor WebAssembly startup, static assets, routing, interactive rendering, Fluent UI/editor components, form validation, localization, and downstream API forwarding. Apply only required compatibility corrections.
4. Validate API OpenAPI generation against the new Microsoft.OpenApi 3.x dependency; change transformer/object-model code only if actual usages require it.
5. Verify EF Core SQL Server query translation and the new default compatibility level 160 against the existing database configuration. Preserve an established lower compatibility contract explicitly if needed; do not silently require a database server upgrade.
6. Exercise SQL client connectivity/TLS behavior under EF 11's Microsoft.Data.SqlClient 7 dependency.
7. Verify migrations are discovered, idempotent script generation succeeds, and the seeder remains safe on both a new disposable database and an already-migrated database. Keep existing migrations and schema intent; do not create a new migration solely because the framework changed.
8. Add a few focused tests to existing suites only for required behavior fixes. Existing InMemory tests are not proof of SQL Server compatibility.

#### Step 4 progress and remaining validation

- Replaced the four obsolete Blazor `EditContext.Validate()` calls with awaited `ValidateAsync()` calls. A session-only harness verified that each form waits for an asynchronous validator and stops on invalid input; the content form also invokes its save callback on valid input. No component tests were added to the CMS API integration-test project.
- An isolated AppHost copy with separate disposable SQL/Azurite volumes and placeholder identity parameters reached healthy service states. Its SQL Server 2022 database applied all ten migrations and created the token-cache table; a second seeder run finished successfully with no pending migrations. The EF 11 tool also discovered all migrations and generated an idempotent script without connecting to a database.
- Representative streaming, blog and proposal list queries returned expected results with test data against that SQL Server at database compatibility levels 160 and 150. The connection used encryption with `TrustServerCertificate=True`; certificate-chain validation and the actual deployment database's compatibility level remain unverified. These checks do not prove compatibility for every query or SQL Server version.
- Both development API OpenAPI endpoints produced version 3.2.0 documents. Anonymous and invalid-bearer requests to protected API list endpoints returned 401. The web host retains `UseAntiforgery`; same-origin and cross-site form posts without tokens both returned 400.
- Manual Entra ID login and sign-in callback testing succeeded. Valid-token antiforgery behavior, authenticated API forwarding, and authenticated Blazor navigation, editing, localization and third-party components still require end-to-end verification. The isolated placeholder-tenant run remains unsuitable for authentication coverage. The CMS API integration-test project still contains no discoverable tests. Confirm the deployment database's compatibility level and SQL authentication/TLS requirements before release.

### 5. Update CI and deployment prerequisites

1. In `.github\workflows\azure-dev.yml`, replace both .NET 10 SDK selections with one consistent .NET 11 setting and update obsolete setup actions where necessary for .NET 11/tooling support.
2. Pin `dotnet-ef` installation to the selected EF 11 package version instead of accepting an unbounded latest tool version.
3. Add or make explicit solution restore/build/test checks before deployment. Preserve database update ordering, Azure authentication, secret/variable names, and existing service topology.
4. In `.github\workflows\code-analysis.yml`, select .NET 11 and compatible setup/CodeQL actions. Ensure CodeQL builds the intended solution with the selected SDK; prefer an explicit build if autobuild does not reliably select it.
5. Verify current `azd` and Aspire tooling can generate/publish the net11.0 application artifacts. Change `azure.yaml` only if a proven compatibility issue requires it.
6. Verify generated SDK/container artifacts select .NET 11 runtime images for each application service, preserving process user, ports, resource references, environment configuration, and scaling settings.
7. Update relevant SDK/container instructions in `docs\deploy-instructions.md` and add concise .NET 11 prerequisites to `README.md`, without rewriting unrelated historical guidance.

#### Step 5 results

- `.github\workflows\azure-dev.yml` now uses `11.0.x` in both jobs, pins `dotnet-ef` to `11.0.1`, and restores/builds/tests the solution before deployment.
- `.github\workflows\code-analysis.yml` now uses .NET `11.0.x`, setup-dotnet v4, and CodeQL v3; restore/build is explicit instead of relying on autobuild.
- `README.md` and `docs\deploy-instructions.md` now document .NET 11 SDK/container usage.
- `azure.yaml` was unchanged because the existing AppHost delegation remains suitable and no proven compatibility issue requires a change.
- This step covers CI/prerequisite edits only; GitHub Actions, Azure provisioning/deployment, image pushes, and live database updates were not executed.

### 6. Verification and acceptance

- `dotnet restore LemonBot.slnx`
- `dotnet build LemonBot.slnx --no-restore -c Release`
- `dotnet test tests\KITT.Core.Test\KITT.Core.Test.csproj --no-build -c Release`
- `dotnet test tests\KITT.Cms.Web.Api.Test\KITT.Cms.Web.Api.Test.csproj --no-build -c Release`
- Generate an idempotent SQL migration script with the pinned EF 11 tool using `src\KITT.Core\KITT.Core.csproj` and `src\KITT.Support.Seeder\KITT.Support.Seeder.csproj`; direct output to a session artifact rather than modifying production databases.
- Validate SQL Server behavior with disposable infrastructure and isolated data. If prerequisites are unavailable, report the validation blocker explicitly.
- Start the exact AppHost through the supported Aspire lifecycle workflow, using isolation where needed. Validate readiness and discover endpoints with Aspire rather than guessing ports; do not disrupt an existing shared instance.
- Smoke-test the three application services, authentication boundaries, Blazor navigation/forms, validation responses, OpenAPI, service discovery, health, and telemetry. Stop only validation resources created for this task.
- Generate and inspect deployment/container artifacts without provisioning Azure or pushing images. Distinguish artifact generation from image-build or deployed-runtime evidence.
- Run repository-provided formatting/lint checks if present, and review the final diff for scope and accidental generated-resource changes.
- Assert every solution target is `net11.0`, framework references are coherent, CI targets .NET 11, and the five excluded projects remain unchanged.
- Report new or remaining advisories/deprecations separately; do not imply that a framework migration removes all vulnerabilities.

#### Step 6 progress

- Completed: Release restore/build of `LemonBot.slnx` succeeded with 34 warnings and no errors.
- Completed: core tests passed (111 passed, 2 skipped).
- Completed: the CMS API test project builds, but discovers no tests.
- Completed: implementation diff scope was reviewed for the CI and documentation changes.
- Remaining: final artifact/container generation, exact AppHost readiness smoke test, valid-token antiforgery and authenticated downstream forwarding checks, deployment-database compatibility/TLS confirmation, and final acceptance review.
- Remaining validation blockers must remain explicit and must not be reported as successful completion.

## Acceptance criteria

**Current status:** Steps 1-5 are implemented and recorded. Step 6 has only partial local verification; the acceptance criteria below are not yet fully met.

All 21 projects restore/build on an 11.0 SDK, both executable test suites pass, applicable runtime behavior is preserved, and CI/deployment tooling targets .NET 11. No older-framework exception is allowed for an included project. Unsupported dependencies or unavailable required validation are explicit blockers, not successful completion. No unrelated refactor, global.json, Azure deployment, live schema mutation, or excluded-project migration is introduced.

## References

- ASP.NET Core migration: https://learn.microsoft.com/aspnet/core/migration/100-to-110?view=aspnetcore-11.0
- EF Core 11 breaking changes: https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-11.0/breaking-changes
- General .NET breaking changes: https://learn.microsoft.com/en-us/dotnet/core/compatibility/breaking-changes
- Stable package versions verified through the NuGet v3 flat-container index; revalidate during implementation.
