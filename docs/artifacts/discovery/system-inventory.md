## Document Control
Phase: Survey
Status: Draft — all sections produced and written for this iteration; produced for the end-of-Survey milestone review, not yet approved. Four measurement tools were unavailable across both stages of this iteration (recorded in Coverage): no `EP-NNN` and no `AN-NNN` is registered in the trace graph, and their anchors are the paths and lines written in Perimeter and Anomalies
Milestone Target: end-of-Survey (SBC) — not yet achieved
Owner: Software Archaeologist
Iteration: 1 (Cycle 1)

## Perimeter
The delivered system is a framework and a module set, not an application: what it does for its users is done by whatever solution is generated from `templates/` on top of `framework/src/`. The boundary drawn here is the boundary of the repository — 28,812 entries — with everything it reaches over a network outside it.

```plantuml
@startuml
title Perimeter of the delivered system — components, the boundary, external systems and stores

skinparam componentStyle rectangle
skinparam packageStyle rectangle

actor "Application developer\n(who builds on ABP)" as ACT_DEV
actor "End user\n(browser, mobile, desktop)" as ACT_END
actor "Tenant administrator" as ACT_TENANT
actor "Maintainer\n(Jose A., per .iari/README.md)" as ACT_MAINT
actor "CI pipeline\n(.github/workflows)" as ACT_CI

package "DELIVERED SYSTEM — the abp repository, 28,812 entries" {

  package "framework/src — 5,993 files\nanchor: framework/src/" {
    component "Volo.Abp.Core\nmodule system, DI, reflection" as FW_CORE
    component "DDD building blocks\nVolo.Abp.Ddd.*, Uow, Data" as FW_DDD
    component "Cross-cutting services\nauthorization, auditing, validation,\nsettings, features, multi-tenancy,\nlocalisation, caching, blob, event bus" as FW_XCUT
    component "HTTP and API surface\nAspNetCore, Mvc, Http, Http.Client" as FW_HTTP
    component "UI kits\nMvc.UI*, BlazoriseUI, MudBlazorUI,\nComponents.Web, Theming" as FW_UI
    component "Provider integrations\nEF Core, MongoDB, Dapper, Redis,\nRabbitMQ, Kafka, Azure, Dapr, MinIO" as FW_PROV
    component "CLI and tooling\nVolo.Abp.Cli, Cli.Core,\nAgentTools, AI" as FW_CLI
  }

  package "modules/ — 5,305 files, 18 solutions\nanchor: modules/" {
    component "Identity family\nAccount, Identity, OpenIddict,\nIdentityServer" as MOD_ID
    component "Administration family\nPermission, Setting, Feature,\nTenant, Users management" as MOD_ADMIN
    component "Infrastructure family\nAudit logging, Background jobs,\nBlob storing (database)" as MOD_INFRA
    component "Content family\nCMS Kit, Blogging, Docs,\nVirtual file explorer, Client simulation" as MOD_CONTENT
    component "Basic theme" as MOD_THEME
  }

  package "npm/ng-packs — 1,544 files\nanchor: npm/ng-packs/" {
    component "@abp/ng.* Angular packages\ncore, theme-shared, theme-basic,\nidentity, account, cms-kit,\nschematics, components" as NG
  }

  package "Other delivered areas" {
    component "templates/ — 1,463 files\napp, app-nolayers, module,\nmicroservice, console, maui, wpf" as TPL
    component "schemas/low-code — 50 schemas\nand manifest.json" as SCHEMA
    component "docs/ — 5,437 files\ndocumentation site content" as DOCS
    component "build, deploy, .github, tools, test\nbuild and release scripts, CI,\nbenchmark harnesses" as BUILD
    component "ai-rules, .agents, .claude\nrule files carried into solutions" as AIRULES
  }

  FW_CORE --> FW_DDD : modules depend on
  FW_DDD --> FW_XCUT
  FW_HTTP --> FW_CORE
  FW_UI --> FW_HTTP
  FW_PROV --> FW_DDD
  FW_CLI --> FW_CORE
  MOD_ID --> FW_HTTP
  MOD_ADMIN --> FW_DDD
  MOD_INFRA --> FW_XCUT
  MOD_CONTENT --> FW_UI
  MOD_THEME --> FW_UI
  NG --> FW_HTTP : HTTP client proxies
  TPL --> FW_CORE : references packages
  TPL --> NG
  SCHEMA --> DOCS : described by
  AIRULES --> TPL : copied in
  BUILD --> TPL
}

package "EXTERNAL SYSTEMS — reached over a network" {
  component "NuGet feeds\nnuget.org, nuget.abp.io,\nMyGet nightly" as EXT_NUGET
  component "abp.io and account.abp.io\nlicence, login, version index" as EXT_ABPIO
  component "GitHub\napi.github.com, raw.githubusercontent.com" as EXT_GH
  component "Relational databases\nSQL Server, PostgreSQL, MySQL,\nOracle, SQLite" as EXT_RDBMS
  component "MongoDB" as EXT_MONGO
  component "Redis" as EXT_REDIS
  component "Message brokers\nRabbitMQ, Kafka, Azure Service Bus,\nRebus, Dapr" as EXT_MQ
  component "Blob providers\nAzure, AWS S3, Google, Aliyun,\nMinIO, Bunny" as EXT_BLOB
  component "SMTP and SMS providers\nMailKit, Twilio, Tencent, Aliyun" as EXT_MSG
  component "Identity providers\nLDAP, external OAuth/OIDC" as EXT_IDP
  component "AI providers and MCP servers" as EXT_AI
  component "Elasticsearch\nDocs full search" as EXT_ES
  component "Schedulers\nHangfire, Quartz, TickerQ" as EXT_SCHED
}

FW_PROV --> EXT_RDBMS
FW_PROV --> EXT_MONGO
FW_PROV --> EXT_REDIS
FW_PROV --> EXT_MQ
FW_PROV --> EXT_BLOB
FW_PROV --> EXT_SCHED
FW_XCUT --> EXT_MSG
FW_XCUT --> EXT_IDP
FW_CLI --> EXT_NUGET
FW_CLI --> EXT_ABPIO
FW_CLI --> EXT_GH
FW_CLI --> EXT_AI
MOD_CONTENT --> EXT_GH
MOD_CONTENT --> EXT_ES
MOD_INFRA --> EXT_SCHED
FW_HTTP --> EXT_IDP

ACT_DEV --> FW_CLI : runs abp commands
ACT_DEV --> TPL : generates a solution
ACT_DEV --> NG : consumes npm packages
ACT_END --> FW_UI : browser and mobile clients
ACT_END --> NG
ACT_TENANT --> MOD_ADMIN : tenants, permissions, settings
ACT_MAINT --> FW_CORE : maintains
ACT_CI --> BUILD : runs workflows

note right of SCHEMA
  No package under framework/src and no
  folder under modules/ implements the
  low-code runtime these schemas describe.
  The schemas are delivered; their consumer is not.
end note

note bottom of ACT_MAINT
  .iari/README.md is one sentence: the
  maintainer and "the ABP core framework".
  It names no other boundary.
end note

@enduml
```

### Components

| Component | Kind | Responsibility | Implemented by |
|---|---|---|---|
| Volo.Abp.Core | Layer | The base every other package builds on: the module system (`AbpModule` with its lifecycle hooks, `ModuleLoader`, `ModuleManager`, `DependsOnAttribute`), conventional dependency injection, type and assembly finding, exceptions, threading, retry, GUIDs, virtual-file primitives | `framework/src/Volo.Abp.Core/` |
| DDD building blocks | Layer | Entities, aggregate roots, value objects, repositories and their registration, domain services, entity change events and their distributed-event mapping, application services with the CRUD and DTO contracts | `framework/src/Volo.Abp.Ddd.Domain/`; `framework/src/Volo.Abp.Ddd.Domain.Shared/`; `framework/src/Volo.Abp.Ddd.Application/`; `framework/src/Volo.Abp.Ddd.Application.Contracts/` |
| Unit of work and data | Layer | The ambient unit of work, its transaction boundary and rollback, database and transaction API binding, connection-string resolution, data filters (soft delete, multi-tenant), data seeding | `framework/src/Volo.Abp.Uow/`; `framework/src/Volo.Abp.Data/` |
| Cross-cutting services | Layer | The framework's reusable concerns, each an independent package: authorization and permissions, auditing, validation, features and global features, settings, multi-tenancy, localisation, timing, caching, blob storing, event bus (local and distributed, inbox and outbox), background jobs and workers, distributed locking, emailing, SMS, text templating, imaging, JSON, object extending and mapping, specifications, serialization, security and claims, Dapr, AI and AgentTools | `framework/src/Volo.Abp.Authorization/`; `framework/src/Volo.Abp.Auditing/`; `framework/src/Volo.Abp.Validation/`; `framework/src/Volo.Abp.Features/`; `framework/src/Volo.Abp.Settings/`; `framework/src/Volo.Abp.MultiTenancy/`; `framework/src/Volo.Abp.Localization/`; `framework/src/Volo.Abp.Caching/`; `framework/src/Volo.Abp.BlobStoring/`; `framework/src/Volo.Abp.EventBus/`; `framework/src/Volo.Abp.BackgroundJobs/`; `framework/src/Volo.Abp.BackgroundWorkers/`; `framework/src/Volo.Abp.DistributedLocking/`; `framework/src/Volo.Abp.Emailing/`; `framework/src/Volo.Abp.TextTemplating/`; `framework/src/Volo.Abp.ObjectExtending/`; `framework/src/Volo.Abp.AI/`; `framework/src/Volo.Abp.AgentTools/` |
| HTTP and API surface | Layer | Hosting and the remote-service surface: the ABP middleware set, conventional controllers (`AbpServiceConvention`), the API definition model and client proxies, dynamic and static C# clients, Swagger, API versioning, SignalR hubs | `framework/src/Volo.Abp.AspNetCore/`; `framework/src/Volo.Abp.AspNetCore.Mvc/`; `framework/src/Volo.Abp.Http/`; `framework/src/Volo.Abp.Http.Client/`; `framework/src/Volo.Abp.AspNetCore.SignalR/`; `framework/src/Volo.Abp.Swashbuckle/` |
| UI kits | Layer | Server-side and client-side UI building blocks: MVC Razor Pages base types and tag helpers, bundling, theming, the Blazorise and MudBlazor component sets, Blazor Server and WebAssembly hosts, and the layout, toolbar and page-alert extension points | `framework/src/Volo.Abp.AspNetCore.Mvc.UI/`; `framework/src/Volo.Abp.AspNetCore.Mvc.UI.Bootstrap/`; `framework/src/Volo.Abp.BlazoriseUI/`; `framework/src/Volo.Abp.MudBlazorUI/`; `framework/src/Volo.Abp.AspNetCore.Components.Web/` |
| Provider integrations | Layer | One package per technology the framework can be pointed at: EF Core and its database providers, MongoDB, Dapper, MemoryDb, Redis caching, RabbitMQ, Kafka, Azure Service Bus, Rebus, Dapr, the blob-store providers, Hangfire, Quartz, TickerQ, MailKit, LDAP, MinIO | `framework/src/Volo.Abp.EntityFrameworkCore/`; `framework/src/Volo.Abp.MongoDB/`; `framework/src/Volo.Abp.Dapper/`; `framework/src/Volo.Abp.Caching.StackExchangeRedis/`; `framework/src/Volo.Abp.EventBus.RabbitMQ/`; `framework/src/Volo.Abp.BlobStoring.Aws/`; `framework/src/Volo.Abp.BackgroundJobs.HangFire/` |
| CLI and tooling | Layer | The `abp` command-line tool: argument parsing, command selection, template-based project generation, module and package installation, proxy generation, localisation translation, build orchestration, an MCP server mode and an agent-tool surface. It also carries the microservice template, which is not under `templates/` | `framework/src/Volo.Abp.Cli/`; `framework/src/Volo.Abp.Cli.Core/`; `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/ProjectBuilding/Templates/` |
| Account module | Subsystem | Login, logout, password check, profile and dynamic claims over one HTTP API (`/api/account`), with MVC pages and an OpenIddict and an IdentityServer variant | `modules/account/src/` |
| Identity module | Subsystem | Users, roles, claims, organisation units, security logs, link users, delegations, sessions and passkeys, with user and role management in MVC, Blazor and Angular | `modules/identity/src/` |
| OpenIddict module | Subsystem | The OpenID Connect server: the token endpoint with six grant types plus extension grants, authorize, end-session and userinfo controllers, applications, scopes, authorisations and tokens with their cleanup worker | `modules/openiddict/src/` |
| IdentityServer module | Subsystem | The IdentityServer-era authorisation server: clients, API resources and scopes, identity resources, persisted grants, device flow, token cleanup | `modules/identityserver/src/` |
| Administration modules | Subsystem | Permission management, setting management, feature management and tenant management, each with its own domain, EF Core and MongoDB stores, HTTP API and UI | `modules/permission-management/src/`; `modules/setting-management/src/`; `modules/feature-management/src/`; `modules/tenant-management/src/`; `modules/users/src/` |
| Audit logging module | Subsystem | Persists the audit log entries and entity changes the framework produces, over EF Core and MongoDB stores; the delivery carries no UI project for it | `modules/audit-logging/src/` |
| Background jobs module | Subsystem | The persistent job store behind `Volo.Abp.BackgroundJobs`: job records, their repository, and the demo hosts for Hangfire, Quartz, RabbitMQ and TickerQ | `modules/background-jobs/src/`; `modules/background-jobs/app/` |
| Blob storing database module | Subsystem | A database-backed `IBlobProvider`, storing containers and blobs as rows instead of in an external store | `modules/blob-storing-database/src/` |
| CMS Kit module | Subsystem | Blogs, blog posts, pages, menus, tags, comments, ratings, reactions, marked items, media descriptors and global resources, in Admin, Common and Public layers | `modules/cms-kit/src/` |
| Blogging module | Subsystem | Blogs, posts, comments, tags and blog users, with a public MVC site and an admin area | `modules/blogging/src/` |
| Docs module | Subsystem | A documentation site built from a GitHub or file-system source: documents, versions, navigation, Elasticsearch full-text search and PDF generation | `modules/docs/src/` |
| Virtual file explorer module | Subsystem | A UI over the framework's virtual file system | `modules/virtual-file-explorer/src/` |
| Client simulation module | Subsystem | A load-simulation harness that runs scenarios against an application and snapshots their progress | `modules/client-simulation/src/`; `modules/client-simulation/demo/` |
| Basic theme module | Subsystem | The free theme in its MVC, Blazor Server, Blazor WebAssembly and MudBlazor forms, plus the demo applications that render every tag helper and component | `modules/basic-theme/src/`; `modules/basic-theme/test/` |
| Angular package workspace | Subsystem | The `@abp/ng.*` packages and the Nx workspace that builds, tests and publishes them, with `dev-app` as the runnable host | `npm/ng-packs/packages/`; `npm/ng-packs/apps/dev-app/` |
| Angular schematics | Component | The generators that write proxy services, add SSR, create libraries and change theme inside a consuming Angular application | `npm/ng-packs/packages/schematics/` |
| Application templates | Subsystem | Six template families, as six folders: layered `app/` (Angular plus aspnet-core with MVC, Blazor Server, Blazor WebApp, Blazor WASM, tiered variants, AuthServer and DbMigrator), `app-nolayers/`, `module/`, `console/`, `maui/`, `wpf/`. The seventh family the documentation offers — microservice — is built from templates embedded in the CLI, not from this folder | `templates/app/`; `templates/app-nolayers/`; `templates/module/`; `templates/console/`; `templates/maui/`; `templates/wpf/` |
| Low-code descriptor schemas | Subsystem | Fifty JSON schemas plus a manifest describing the metadata model a low-code runtime would consume; no runtime implementation of it is in the delivery | `schemas/low-code/` |
| Build and release tooling | Component | The PowerShell build and test scripts, the deploy scripts, the NuGet and npm publish scripts and the GitHub Actions workflows | `build/`; `deploy/`; `nupkg/`; `.github/workflows/` |
| Repository tools | Component | Three auxiliary executables: a Go GitHub changelog generator, a C# localisation-key synchronizer, and benchmark harnesses that generate and measure two solutions | `tools/github-changelog-generator/`; `tools/localization-key-synchronizer/`; `test/AbpNet10vsNet11PerfTest/`; `test/AbpPerfTest/` |
| AI rule files | Component | Nineteen `.mdc` rule files describing how an ABP solution is written, replicated as `.agents/skills/*/SKILL.md` and `.claude/skills/*/SKILL.md`, and copied into generated solutions | `ai-rules/`; `.agents/`; `.claude/` |

### External actors and systems

| External actor or system | Reached through | Anchor |
|---|---|---|
| Application developer | Service — runs `abp` commands; also consumes the NuGet and npm packages | `framework/src/Volo.Abp.Cli/Volo/Abp/Cli/Program.cs`; `npm/ng-packs/package.json` |
| End user, in a browser or a native shell | Service — HTTP and WebSocket requests to a generated application, which mounts the framework's middleware, MVC pages and hub types | `framework/src/Volo.Abp.AspNetCore/Volo/Abp/AspNetCore/AbpAspNetCoreModule.cs`; `framework/src/Volo.Abp.AspNetCore.SignalR/Volo/Abp/AspNetCore/SignalR/AbpHub.cs` |
| Tenant administrator | Service — the tenant, permission, setting and feature screens of a generated application | `modules/tenant-management/src/Volo.Abp.TenantManagement.Web/Pages/TenantManagement/Tenants/Index.cshtml`; `modules/permission-management/src/Volo.Abp.PermissionManagement.Web/Pages/AbpPermissionManagement/PermissionManagementModal.cshtml` |
| CI pipeline | Service — invokes the build and test scripts from the workflows | `.github/workflows/build-and-test.yml`; `.github/workflows/angular.yml`; `build/build-all.ps1`; `build/test-all.ps1` |
| nuget.org and nuget.abp.io | Remote call — package restore and version lookup | `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/CliUrls.cs` (`NuGetRootPathProduction = "https://nuget.abp.io/"`); `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/Commands/Services/PackageVersionCheckerService.cs` |
| abp.io and account.abp.io | Remote call — licence and API-key checks, version index, template catalogue | `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/CliUrls.cs` (`WwwAbpIoProduction`, `AccountAbpIoProduction`); `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/Licensing/AbpIoApiKeyService.cs` |
| GitHub (api.github.com, raw.githubusercontent.com) | Remote call — document source for the Docs module, release listing for the CLI's version check, issue API for the changelog generator | `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/CliUrls.cs` (`LatestVersionCheckFullPath`); `modules/docs/src/Volo.Docs.Domain/Volo/Docs/GitHub/Documents/GithubDocumentSource.cs`; `tools/github-changelog-generator/` |
| Elasticsearch | Remote call — the Docs module's full-text search | `modules/docs/src/Volo.Docs.Domain/Volo/Docs/Documents/FullSearch/Elastic/ElasticDocumentFullSearch.cs`; `modules/docs/src/Volo.Docs.Domain/Volo/Docs/Documents/FullSearch/Elastic/DocsElasticSearchOptions.cs` |
| Relational databases (SQL Server, PostgreSQL, MySQL, Oracle, SQLite) | Data manager — an EF Core `DbContext` per module | `framework/src/Volo.Abp.EntityFrameworkCore.SqlServer/`; `framework/src/Volo.Abp.EntityFrameworkCore.PostgreSql/`; `framework/src/Volo.Abp.EntityFrameworkCore.MySQL/`; `framework/src/Volo.Abp.EntityFrameworkCore.Oracle/`; `framework/src/Volo.Abp.EntityFrameworkCore.Sqlite/` |
| MongoDB | Data manager — a per-module `AbpMongoDbContext` | `framework/src/Volo.Abp.MongoDB/`; `modules/identity/src/Volo.Abp.Identity.MongoDB/Volo/Abp/Identity/MongoDB/AbpIdentityMongoDbContext.cs` |
| Redis | Remote call — distributed cache and distributed lock | `framework/src/Volo.Abp.Caching.StackExchangeRedis/` |
| Message brokers (RabbitMQ, Kafka, Azure Service Bus, Rebus, Dapr) | Messaging — the distributed event bus and the RabbitMQ background-job queue | `framework/src/Volo.Abp.RabbitMQ/`; `framework/src/Volo.Abp.EventBus.RabbitMQ/`; `framework/src/Volo.Abp.EventBus.Kafka/`; `framework/src/Volo.Abp.EventBus.Azure/`; `framework/src/Volo.Abp.BackgroundJobs.RabbitMQ/` |
| Blob stores (Azure, AWS S3, Google Cloud, Aliyun OSS, MinIO, Bunny) | Remote call — one `IBlobProvider` per provider | `framework/src/Volo.Abp.BlobStoring.Azure/`; `framework/src/Volo.Abp.BlobStoring.Aws/`; `framework/src/Volo.Abp.BlobStoring.Google/`; `framework/src/Volo.Abp.BlobStoring.Aliyun/`; `framework/src/Volo.Abp.BlobStoring.Minio/`; `framework/src/Volo.Abp.BlobStoring.Bunny/` |
| SMTP servers | Remote call — the email senders | `framework/src/Volo.Abp.Emailing/Volo/Abp/Emailing/Smtp/SmtpEmailSender.cs`; `framework/src/Volo.Abp.MailKit/Volo/Abp/MailKit/MailKitSmtpEmailSender.cs` |
| SMS gateways (Aliyun, Tencent Cloud) | Remote call — an `ISmsSender` per gateway | `framework/src/Volo.Abp.Sms.Aliyun/`; `framework/src/Volo.Abp.Sms.TencentCloud/` |
| LDAP directory and external OAuth/OIDC providers | Remote call — the LDAP manager and the external-login provider base | `framework/src/Volo.Abp.Ldap/Volo/Abp/Ldap/LdapManager.cs`; `modules/identity/src/Volo.Abp.Identity.Domain/Volo/Abp/Identity/ExternalLoginProviderBase.cs` |
| AI providers and MCP servers | Remote call — chat clients, kernels, the agent-tool invoker and the MCP endpoint | `framework/src/Volo.Abp.AI/`; `framework/src/Volo.Abp.AgentTools.Mcp/Volo/Abp/AgentTools/Mcp/AgentToolsMcpEndpoint.cs`; `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/Commands/Services/McpHttpClientService.cs` |
| Scheduler dashboards and their storage (Hangfire, Quartz, TickerQ) | Data manager — each scheduler persists its job state in the application's database | `framework/src/Volo.Abp.BackgroundJobs.HangFire/`; `framework/src/Volo.Abp.BackgroundJobs.Quartz/`; `framework/src/Volo.Abp.BackgroundJobs.TickerQ/`; `framework/src/Volo.Abp.HangFire/` |
| The repository's maintainer | — works on the repository itself, not through a running instance of it | `.iari/README.md` |

### Entry points

| ID | Entry point | Kind | Initiated by | Anchor |
|---|---|---|---|---|
| EP-001 | `abp <command>` — the CLI's single command line; `Program.Main` builds an `AbpCliModule` application and hands the arguments to `CliService.RunAsync`, which parses them and asks `CommandSelector` for the `IConsoleCommand` type to resolve | Service operation | Application developer | `framework/src/Volo.Abp.Cli/Volo/Abp/Cli/Program.cs:14-60`; `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/CliService.cs:87-146`; `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/Commands/CommandSelector.cs:19-27` |
| EP-002 | `abp prompt` — an interactive loop that reads a command line, parses it and executes it until `exit` | Service operation | Application developer | `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/CliService.cs:148-186` |
| EP-003 | `abp batch <file>` — reads a file of commands, skipping blanks and `#` comments, and executes each line | Service operation | Application developer | `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/CliService.cs:188-224` |
| EP-004 | Any of the 54 commands registered under `Commands/` — `new`, `add-package`, `add-module`, `generate-proxy`, `build`, `bundle`, `install-libs`, `translate`, `switch-to-*`, `suite`, `mcp`, and the rest | Service operation | Application developer | `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/Commands/` (54 files); `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/Commands/NewCommand.cs`; `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/Commands/McpCommand.cs` |
| EP-005 | `abp cli update` and `abp cli remove` — updates or uninstalls the global tool, resolving the latest preview through the NuGet checker | Service operation | Application developer | `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/Commands/CliCommand.cs:38-114` |
| EP-006 | `abp mcp` — the CLI in MCP server mode, where stdout carries a JSON-RPC stream and logging is redirected to `abp-cli-mcp-logs.txt` | Service operation | An MCP client, over stdio | `framework/src/Volo.Abp.Cli/Volo/Abp/Cli/Program.cs:31-36`; `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/CliService.cs:95-107` |
| EP-007 | `GET /api/abp/api-definition` — the application's whole API description, the source the client-proxy generators read | Service operation | Any HTTP client | `framework/src/Volo.Abp.AspNetCore.Mvc/Volo/Abp/AspNetCore/Mvc/ApiExploring/AbpApiDefinitionController.cs:8-23` |
| EP-008 | `POST /api/account/login` — password sign-in with remembered state, writing an identity security log entry and clearing the shared user's dynamic-claims cache | Service operation | End user, through an MVC page or an Angular form | `modules/account/src/Volo.Abp.Account.Web/Areas/Account/Controllers/AccountController.cs:55-86` |
| EP-009 | `GET /api/account/logout` — security-log entry, then sign-out | Service operation | End user | `modules/account/src/Volo.Abp.Account.Web/Areas/Account/Controllers/AccountController.cs:88-99` |
| EP-010 | `POST /api/account/check-password`, with the API-explorer-hidden `checkPassword` alias — verifies a password without signing in | Service operation | End user or a client application | `modules/account/src/Volo.Abp.Account.Web/Areas/Account/Controllers/AccountController.cs:101-125` |
| EP-011 | `POST /connect/token` — the OpenID Connect token endpoint, dispatching to password, authorization-code, refresh-token, device-code, client-credentials and token-exchange handlers, then to any registered extension grant | Service operation | Client applications | `modules/openiddict/src/Volo.Abp.OpenIddict.AspNetCore/Volo/Abp/OpenIddict/Controllers/TokenController.cs:10-52`; `modules/openiddict/src/Volo.Abp.OpenIddict.AspNetCore/Volo/Abp/OpenIddict/Controllers/TokenController.Password.cs` |
| EP-012 | `/connect/authorize` and `/connect/endsession` — the interactive authorisation and logout endpoints | Service operation | End user, redirected by a client application | `modules/openiddict/src/Volo.Abp.OpenIddict.AspNetCore/Volo/Abp/OpenIddict/Controllers/AuthorizeController.cs`; `modules/openiddict/src/Volo.Abp.OpenIddict.AspNetCore/Volo/Abp/OpenIddict/Controllers/EndSessionController.cs` |
| EP-013 | The background-job poll loop — `AbpAsyncTimer` fires `BackgroundJobWorker.RunAsync`, which takes a distributed lock, reads the waiting jobs and executes them, sequentially or in parallel per job | Platform event | The application's own timer, or a Hangfire, Quartz or TickerQ adapter | `framework/src/Volo.Abp.BackgroundJobs/Volo/Abp/BackgroundJobs/BackgroundJobWorker.cs:60-96` |
| EP-014 | `TokenCleanupBackgroundWorker` — a periodic worker that takes a distributed lock and deletes expired OpenIddict tokens | Platform event | The application's own timer | `modules/openiddict/src/Volo.Abp.OpenIddict.Domain/Volo/Abp/OpenIddict/Tokens/TokenCleanupBackgroundWorker.cs:12-46` |
| EP-015 | `DocumentPdfGenerateJob` — a background job that renders a Docs project's documents to PDF | Platform event | The Docs admin API, enqueuing the job | `modules/docs/src/Volo.Docs.Admin.Application/Volo/Docs/Admin/BackgroundJobs/DocumentPdfGenerateJob.cs` |
| EP-016 | SignalR hubs — every hub deriving from `AbpHub` or `AbpHub<T>`, mounted at the route its hub config gives | Service operation | End user's browser or native client | `framework/src/Volo.Abp.AspNetCore.SignalR/Volo/Abp/AspNetCore/SignalR/AbpHub.cs:19-26`; `framework/src/Volo.Abp.AspNetCore.SignalR/Volo/Abp/AspNetCore/SignalR/HubRouteAttribute.cs` |
| EP-017 | The Angular `dev-app` shell — routes for home, dynamic form and localisation test, mounting the account, identity, tenant-management and setting-management packages | Screen | Application developer, running the workspace | `npm/ng-packs/apps/dev-app/src/app/app.routes.ts:3-36` |
| EP-018 | The Angular account screens — login, register, forgot-password, reset-password, change-password, manage-profile | Screen | End user | `npm/ng-packs/packages/account/src/lib/components/` |
| EP-019 | The Angular user and role management screens | Screen | Tenant administrator | `npm/ng-packs/packages/identity/src/lib/components/users/users.component.ts`; `npm/ng-packs/packages/identity/src/lib/components/roles/roles.component.ts` |
| EP-020 | The Angular tenant management screen | Screen | Host administrator | `npm/ng-packs/packages/tenant-management/src/lib/components/tenants/tenants.component.ts` |
| EP-021 | The Angular setting management screens | Screen | Administrator or user | `npm/ng-packs/packages/setting-management/src/lib/components/setting-management.component.ts`; `npm/ng-packs/packages/setting-management/config/src/lib/components/email-setting-group/email-setting-group.component.ts` |
| EP-022 | The MVC account pages — login, register, forgot-password, reset-password, manage, logged-out, access-denied | Screen | End user | `modules/account/src/Volo.Abp.Account.Web/Pages/Account/Login.cshtml`; `modules/account/src/Volo.Abp.Account.Web/Pages/Account/Register.cshtml`; `modules/account/src/Volo.Abp.Account.Web/Pages/Account/Manage.cshtml` |
| EP-023 | The MVC identity pages — user and role list with their create and edit modals | Screen | Tenant administrator | `modules/identity/src/Volo.Abp.Identity.Web/Pages/Identity/Users/Index.cshtml`; `modules/identity/src/Volo.Abp.Identity.Web/Pages/Identity/Roles/Index.cshtml` |
| EP-024 | The MVC tenant management page with its create and edit modals | Screen | Host administrator | `modules/tenant-management/src/Volo.Abp.TenantManagement.Web/Pages/TenantManagement/Tenants/Index.cshtml` |
| EP-025 | The Docs site — document browsing by project, version and language, plus its search page and table of contents | Screen | Documentation reader | `modules/docs/src/Volo.Docs.Web/Pages/Documents/Index.cshtml`; `modules/docs/src/Volo.Docs.Web/Pages/Documents/Search.cshtml`; `modules/docs/src/Volo.Docs.Web/Pages/Documents/Project/Index.cshtml` |
| EP-026 | The Docs admin pages — projects, documents, pull, generate-PDF and PDF-file management | Screen | Documentation administrator | `modules/docs/src/Volo.Docs.Admin.Web/Pages/Docs/Admin/Projects/Index.cshtml`; `modules/docs/src/Volo.Docs.Admin.Web/Pages/Docs/Admin/Documents/Index.cshtml` |
| EP-027 | The CMS Kit public pages — a blog post, the blog index and a content page | Screen | Public site visitor | `modules/cms-kit/src/Volo.CmsKit.Public.Web/Pages/Public/CmsKit/Blogs/BlogPost.cshtml`; `modules/cms-kit/src/Volo.CmsKit.Public.Web/Pages/Public/CmsKit/Pages/Index.cshtml` |
| EP-028 | The CMS Kit admin pages — blogs, blog posts, pages, menus, tags, comments, global resources | Screen | Content administrator | `modules/cms-kit/src/Volo.CmsKit.Admin.Web/Pages/CmsKit/Pages/Index.cshtml`; `modules/cms-kit/src/Volo.CmsKit.Admin.Web/Pages/CmsKit/Blogs/Index.cshtml` |
| EP-029 | The Blogging site — post list, post detail, new and edit post, members | Screen | Blog author and reader | `modules/blogging/src/Volo.Blogging.Web/Pages/Blogs/Posts/Index.cshtml`; `modules/blogging/src/Volo.Blogging.Web/Pages/Blogs/Posts/Detail.cshtml` |
| EP-030 | The virtual file explorer page — browses the application's virtual file system and shows a file's content | Screen | Developer or administrator | `modules/virtual-file-explorer/src/Volo.Abp.VirtualFileExplorer.Web/Pages/VirtualFileExplorer/Index.cshtml` |
| EP-031 | The client simulation page — starts a scenario run and shows its snapshot | Screen | Performance tester | `modules/client-simulation/src/Volo.ClientSimulation.Web/Pages/ClientSimulation/Index.cshtml`; `modules/client-simulation/src/Volo.ClientSimulation.Web/Pages/ClientSimulation/SimulationArea.cshtml` |
| EP-032 | The basic theme demo applications — one page per tag helper and per Blazor component | Screen | Application developer | `modules/basic-theme/test/Volo.Abp.AspNetCore.Mvc.UI.Bootstrap.Demo/Pages/Components/`; `modules/basic-theme/test/Volo.Abp.AspNetCore.Mvc.UI.Theme.Basic.Demo/Pages/Components/` |
| EP-033 | `github-changelog-generator` — a Go console tool that reads a repository's issues and writes release notes | Service operation | Maintainer, from the command line | `tools/github-changelog-generator/src/GithubChangelogGenerator/main.go` |
| EP-034 | `LocalizationKeySynchronizer` — a console tool that compares localisation JSON files and reports missing keys | Service operation | Maintainer, from the command line | `tools/localization-key-synchronizer/src/Program.cs` |
| EP-035 | The GitHub Actions workflows — build-and-test, angular, publish-release, codeql, labeler, docs-syntax check and the version updaters | Platform event | CI pipeline | `.github/workflows/build-and-test.yml`; `.github/workflows/angular.yml`; `.github/workflows/publish-release.yml`; `.github/workflows/check-docs-syntax.yml` |

The audit-log screens the documentation describes are **not** an entry point of this delivery. `docs/en/modules/index.md` lists "Audit logging (Pro)" as the module that carries the reporting UI, `docs/en/modules/audit-logging-pro.md` documents those screens — the audit-log list and detail modal, the entity-change list and its two history modals, the Excel export and the settings tab — and `modules/audit-logging/src/` holds five projects, none of them a web project. The screens therefore belong to the licensed module, not to the free one delivered here, and no row stands for them.

Rows EP-004, EP-012, EP-015 and EP-035 state the entry point as the code declares it; their bodies were not opened this iteration, so what each does beyond its declared contract is a hypothesis until Excavation reads it. The bodies behind EP-001 to EP-011, EP-013, EP-014 and EP-016 were opened and are recorded from what they run.

## Technology and Size
One repository, five build systems' worth of technology: .NET (C# and Razor), TypeScript and Angular, PowerShell orchestration, JSON-schema metadata, and two auxiliary tools in Go and C#. The .NET side is the largest by far — 5,993 files in `framework/src` and 1,767 in `framework/test` alone.

**Versions, from the four files that hold them.** `global.json` pins SDK `11.0.100` with `rollForward: latestFeature`. `common.props` sets `Version` to `11.1.0-preview` and `LeptonXVersion` to `6.1.0-preview`, and licenses the packages `LGPL-3.0-only`. `Directory.Packages.props` turns on central package management and pins every dependency in one place — `Microsoft.EntityFrameworkCore 11.0.0`, `OpenIddict.* 7.10.0`, `IdentityServer4 4.1.2`, `Autofac 9.1.0`, `MongoDB.Driver 3.14.1`, `RabbitMQ.Client 7.1.2`, `Confluent.Kafka 2.11.1`, `Elastic.Clients.Elasticsearch 8.19.27`, `Blazorise 2.3.0`, `MudBlazor 9.7.0`, `Microsoft.SemanticKernel 1.71.0`, `ModelContextProtocol 1.1.0`, `TickerQ 10.2.0`. Two pins are deliberately off the release line and the file says why: `MySql.EntityFrameworkCore 11.0.0-preview`, with the comment that 10.x fails on EF Core 11, and `Microsoft.AspNetCore.Razor.Language 6.0.36`, held on the 6.0 line while the rest of ASP.NET Core is `11.0.0`. `latest-versions.json` tops out at `11.0.1` (`leptonx 6.0.1`) — the released version the CLI advertises — while `common.props` already carries `11.1.0-preview` for the code in the tree.

**Angular.** `npm/ng-packs/package.json` is an Nx workspace on Angular `~22.1.0`, TypeScript `~6.0.0`, Nx `~22.7.5`; it runs tests on two harnesses at once — Jest `~30.4.2` with `jest-preset-angular`, and Vitest `^4.0.0` — the packages migrating one at a time. Its own `license` field reads `MIT`, unlike the .NET packages' `LGPL-3.0-only`.

```plantuml
@startuml
title Technology per area, with the version each area is pinned to

skinparam componentStyle rectangle
skinparam packageStyle rectangle

package "Version authorities" {
  component ["global.json\nSDK 11.0.100, rollForward latestFeature"] as V1
  component ["common.props\nVersion 11.1.0-preview\nLeptonXVersion 6.1.0-preview\nLGPL-3.0-only"] as V2
  component ["Directory.Packages.props\ncentral package management\n~200 pinned PackageVersion"] as V3
  component ["latest-versions.json\n11.0.1 released, leptonx 6.0.1"] as V4
  component ["npm/ng-packs/package.json\nAngular ~22.1.0, TS ~6.0.0, Nx ~22.7.5\nMIT"] as V5
}

package ".NET — C#, Razor, MSBuild" {
  component ["framework/src\n5,993 files\nVolo.Abp.* packages"] as A_FW
  component ["framework/test\n1,767 files\nxunit, Shouldly, NSubstitute"] as A_FWT
  component ["modules/\n5,305 files, 18 solutions\nper-module .slnx + .abpmdl + .abppkg"] as A_MOD
  component ["templates/\n1,463 files, 6 family folders\nmicroservice lives in the CLI"] as A_TPL
  component ["test/ benchmark and perf harnesses\n674 files"] as A_TEST
}

package "TypeScript / Angular" {
  component ["npm/ng-packs\n1,544 files\nNx workspace, 16 packages"] as A_NG
  component ["npm/packs\n192 files\nasset packs with abp.resourcemapping.js"] as A_PACKS
}

package "Scripting and configuration" {
  component ["build/, deploy/, nupkg/\nPowerShell .ps1"] as A_PS
  component [".github/workflows\n13 YAML workflows"] as A_YML
  component ["schemas/low-code\n50 JSON Schema files + manifest"] as A_JSON
}

package "Other languages" {
  component ["tools/github-changelog-generator\nGo, cobra CLI"] as A_GO
  component ["tools/localization-key-synchronizer\nC# console"] as A_CS
}

V1 --> A_FW : SDK resolves
V2 --> A_FW : version, licence
V3 --> A_FW : every dependency
V3 --> A_MOD
V3 --> A_TPL
V4 --> A_FW : what the CLI advertises
V5 --> A_NG

note right of A_FW
  Volo.Abp.Core targets
  netstandard2.0;netstandard2.1;
  net8.0;net9.0;net10.0;net11.0
  in one package.
end note

note bottom of A_MOD
  Each module is its own solution (.slnx) with an
  abpmdl descriptor and per-package abppkg files —
  18 build roots, not one.
end note

@enduml
```

| Area | Language | Platform and frameworks, with version | Files | Anchor |
|---|---|---|---|---|
| `framework/src` | C#, Razor, JSON | .NET; `TargetFrameworks` = `netstandard2.0;netstandard2.1;net8.0;net9.0;net10.0;net11.0`; SDK `11.0.100`; version `11.1.0-preview`; ASP.NET Core `11.0.0`, EF Core `11.0.0`, OpenIddict `7.10.0`, Autofac `9.1.0` | 5,993 | `framework/src/`; `global.json`; `common.props`; `Directory.Packages.props`; `framework/src/Volo.Abp.Core/Volo.Abp.Core.csproj` |
| `framework/test` | C# | .NET; xunit `2.9.3`, Shouldly `4.3.0`, NSubstitute `5.3.0`, coverlet `6.0.4`; every project ends `.Tests` or `.TestBase`, which `Directory.Build.props` uses to set `IsTestProject` | 1,767 | `framework/test/`; `Directory.Build.props`; `Directory.Packages.props` |
| `framework/` root | MSBuild XML | `Volo.Abp.slnx` (the solution), `Volo.Abp.abpsln`, `Volo.Abp.abpmdl`, `Volo.Abp.sln.DotSettings` | 5, plus the two folders | `framework/Volo.Abp.slnx`; `framework/Volo.Abp.abpmdl` |
| `modules/` | C#, Razor, SCSS | .NET on the `11.0.0` line; each module its own `.slnx` and `.abpmdl`, each package an `.abppkg`; EF Core `11.0.0` and MongoDB.Driver `3.14.1` for the two store families | 5,305 | `modules/`; `modules/identity/Volo.Abp.Identity.slnx`; `modules/identity/Volo.Abp.Identity.abpmdl` |
| `modules/cms-kit` | C#, Razor, SCSS, JS | .NET; host apps including an IdentityServer host, Docker Compose and a `database/` Dockerfile for migrations | 949 | `modules/cms-kit/`; `modules/cms-kit/docker-compose.yml`; `modules/cms-kit/database/Dockerfile` |
| `modules/blogging` | C#, Razor, SCSS, JS | .NET; an MVC site with its own SCSS build (`compilerconfig.json`, `gulpfile.js`, `yarn.lock`) | 421 | `modules/blogging/`; `modules/blogging/src/Volo.Blogging.Web/compilerconfig.json` |
| `modules/openiddict` | C#, Razor, TypeScript | .NET; OpenIddict `7.10.0`; the `app/` folder holds five demo clients, one of them an Angular workspace | 466 | `modules/openiddict/`; `modules/openiddict/app/angular/package.json`; `Directory.Packages.props` |
| `modules/identity` | C#, Razor | .NET; ASP.NET Core Identity, with Blazor, Blazor WebAssembly, MudBlazor and MVC UI faces | 551 | `modules/identity/`; `modules/identity/src/Volo.Abp.Identity.AspNetCore/` |
| `modules/identityserver` | C# | .NET; `IdentityServer4 4.1.2` and `IdentityServer4.AspNetIdentity 4.1.2` — the pre-OpenIddict line, still built | 236 | `modules/identityserver/`; `Directory.Packages.props` |
| `modules/docs` | C#, Razor, TypeScript, SCSS | .NET; Octokit `14.0.0`, Markdig.Signed `0.42.0`, Elastic.Clients.Elasticsearch `8.19.27`, PDFsharp `6.2.4`, Scriban `7.2.5` | 595 | `modules/docs/`; `Directory.Packages.props`; `modules/docs/src/Volo.Docs.Domain/Volo/Docs/GitHub/Documents/GithubDocumentSource.cs` |
| `modules/basic-theme` | C#, Razor, CSS, JS | .NET; Blazorise `2.3.0` and MudBlazor `9.7.0`; two demo applications per UI family | 305 | `modules/basic-theme/`; `Directory.Packages.props` |
| `modules/permission-management` | C#, Razor, Blazor, JS | .NET; MVC, Blazor, Blazor Server, Blazor WebAssembly and MudBlazor UI packages | 295 | `modules/permission-management/src/` |
| `modules/setting-management` | C#, Razor, Blazor, JS | .NET; the same five UI faces, plus a demo app | 282 | `modules/setting-management/src/` |
| `modules/feature-management` | C#, Razor, Blazor, JS | .NET; five UI faces; Riok.Mapperly `4.3.1` for its mapping | 246 | `modules/feature-management/src/` |
| `modules/tenant-management` | C#, Razor, Blazor, JS | .NET; five UI faces, Mapperly mapping | 210 | `modules/tenant-management/src/` |
| `modules/blob-storing-database` | C# | .NET; EF Core `11.0.0` and MongoDB stores, plus a console host | 120 | `modules/blob-storing-database/` |
| `modules/audit-logging` | C# | .NET; EF Core and MongoDB stores, no UI project | 117 | `modules/audit-logging/src/` |
| `modules/background-jobs` | C# | .NET; Hangfire `1.8.21`, Quartz `3.15.0`, TickerQ `10.2.0`, RabbitMQ.Client `7.1.2` demo hosts | 112 | `modules/background-jobs/app/`; `Directory.Packages.props` |
| `modules/account` | C#, Razor | .NET; MVC pages, OpenIddict and IdentityServer variants | 202 | `modules/account/src/` |
| `modules/virtual-file-explorer` | C#, Razor, JS | .NET; one MVC page plus a demo app with a `Directory.Packages.props` of its own | 85 | `modules/virtual-file-explorer/` |
| `modules/client-simulation` | C#, Razor, SCSS | .NET; a simulation engine and a web host | 60 | `modules/client-simulation/` |
| `modules/users` | C# | .NET; abstractions, domain, EF Core and MongoDB base repositories | 52 | `modules/users/src/` |
| `npm/ng-packs` | TypeScript, HTML, SCSS | Angular `~22.1.0`, TypeScript `~6.0.0`, Nx `~22.7.5`, ng-packagr `~22.1.0`, ng-bootstrap `~21.0.0`, ngx-datatable `~25.1.0`, Jest `~30.4.2` and Vitest `^4.0.0`; licence `MIT` | 1,544 | `npm/ng-packs/package.json`; `npm/ng-packs/nx.json`; `npm/ng-packs/tsconfig.base.json` |
| `npm/packs` | JavaScript, JSON | Node asset packs; each carries a `package.json` and an `abp.resourcemapping.js` mapping its files into the bundling system | 192 | `npm/packs/core/abp.resourcemapping.js`; `npm/packs/utils/package.json` |
| `templates/` | C#, Razor, TypeScript, HTML, XAML | Six family folders: layered `app/` (Angular plus aspnet-core with MVC, Blazor Server, Blazor WebApp, Blazor WASM, tiered variants, AuthServer and DbMigrator), `app-nolayers/`, `module/`, `console/`, `maui/`, `wpf/`; `templates/Directory.Packages.props` and `templates/NuGet.Config` pin the generated projects. The microservice family is not here — it is built from templates embedded in the CLI | 1,463 | `templates/app/`; `templates/app-nolayers/`; `templates/module/`; `templates/console/`; `templates/maui/`; `templates/wpf/`; `templates/Directory.Packages.props` |
| `schemas/low-code` | JSON Schema | Draft-style JSON Schema, 50 descriptor files plus `manifest.json` declaring `"version": "10.8"` and a `publicBaseUrl` under `rel-10.8` | 51 | `schemas/low-code/manifest.json`; `schemas/low-code/definitions/` |
| `docs/` | Markdown, JSON, images | The documentation site content and its navigation and parameter files; no site generator is in the repository | 5,437 | `docs/en/`; `docs/en/docs-nav.json`; `docs/en/docs-params.json`; `docs/docs-langs.json` |
| `build/`, `deploy/`, `nupkg/` | PowerShell | PowerShell scripts: `build-all.ps1`, `test-all.ps1`, the eight numbered deploy steps, the NuGet pack and push scripts, plus the `plink.exe` and `nuget.exe` binaries | 23 | `build/build-all.ps1`; `build/test-all.ps1`; `deploy/`; `nupkg/` |
| `.github/` | YAML, Python, C# | 13 workflows (build-and-test, angular, publish-release, codeql, labeler, docs-syntax, version updaters, stale, auto-merge-forward, image-compression, cancel-workflow, auto-add-seo, NuGet version detector), 7 issue templates, and eight scripts including a C# docs-syntax checker and Python version updaters | 33 | `.github/workflows/`; `.github/scripts/` |
| `test/` | C#, JavaScript, SQL | Two benchmark harnesses: `AbpPerfTest` (.NET plus JMeter plans) and `AbpNet10vsNet11PerfTest` (two generated ABP solutions, k6 scenarios, a report folder) | 674 | `test/AbpPerfTest/`; `test/AbpNet10vsNet11PerfTest/`; `test/AbpNet10vsNet11PerfTest/k6/scenario.js` |
| `tools/` | Go, C# | `github-changelog-generator` in Go (`go.mod`, cobra), `localization-key-synchronizer` in C# (.NET console), plus two prebuilt executables | 31 | `tools/github-changelog-generator/src/GithubChangelogGenerator/go.mod`; `tools/localization-key-synchronizer/src/LocalizationKeySynchronizer.csproj` |
| `ai-rules/`, `.agents/`, `.claude/` | Markdown with YAML frontmatter | 19 `.mdc` rule files and 18 plus 19 `SKILL.md` mirrors; no build, consumed by AI coding tools and copied into generated solutions | 56 | `ai-rules/`; `.agents/skills/`; `.claude/skills/` |
| `source-code/`, `studio/` | C#, ZIP | 18 `.csproj` plus 18 `.zip` of pre-packaged module source, in two identical trees; nothing in either tree builds those sources from the repository | 73 | `source-code/`; `studio/source-codes/` |
| `apiSpec/` | Markdown | One file, `Microsoft_AspNetCore_Routing_AbpEndpointRouterOptions.md` — an API specification note, not code | 1 | `apiSpec/` |

Two size facts decide where the next phases read. The framework is not one project: `framework/src` holds roughly 130 package directories and `modules/` holds 18 independent solutions that each build and version separately — a change to `Volo.Abp.Core` reaches every one of them at once, while a change inside `modules/cms-kit` reaches nothing else. And the largest verification surfaces are not product code: `modules/basic-theme/test/` holds two demo applications with 49 and 48 component pages, and `test/AbpNet10vsNet11PerfTest/` carries 383 files of generated benchmark solutions plus a report folder.

## Persistent Data

The delivery ships no single database. It ships a per-module store definition, in two families, and a set of framework-level stores that only exist inside a consuming application. What is in the repository is the schema definition and, for some modules, the migration history; the tables themselves are created when a generated application runs its migrator.

```plantuml
@startuml
title Persistent stores of the delivered system — one schema per module, two provider families

skinparam componentStyle rectangle
skinparam packageStyle rectangle

package "Schema definitions in the delivery" {
  component ["Identity family\nIdentityDbContext: Users, Roles, ClaimTypes,\nOrganizationUnits, SecurityLogs, LinkUsers,\nUserDelegations, Sessions"] as S_ID
  component ["OpenIddict schema\napplications, authorizations, scopes, tokens"] as S_OIDC
  component ["IdentityServer schema\nclients, api resources, api scopes,\nidentity resources, persisted grants,\ndevice flow codes"] as S_IDS
  component ["Administration schemas\npermission grants and definitions,\nsettings, feature values, tenants"] as S_ADMIN
  component ["Audit schema\nAuditLogs, entity changes,\nproperty changes, excel files"] as S_AUDIT
  component ["Background-jobs schema\njob records"] as S_JOBS
  component ["Blob-storing schema\ncontainers and blobs"] as S_BLOB
  component ["CMS Kit schema\nblogs, posts, pages, menus, tags,\ncomments, ratings, reactions, media"] as S_CMS
  component ["Blogging schema\nblogs, posts, comments, tags, users"] as S_BLOG
  component ["Docs schema\nprojects, documents, pdf files"] as S_DOCS
  component ["Framework-level stores\noutbox and inbox records,\ndistributed cache, BLOB containers"] as S_FW
  component ["Scheduler schemas\nHangfire, Quartz, TickerQ tables"] as S_SCHED
}

package "Provider families" {
  component ["EF Core\nDbContext + migrations per module"] as P_EF
  component ["MongoDB\nAbpMongoDbContext per module\nno migrations"] as P_MONGO
}

package "A generated application's database" {
  database "Relational: SQL Server,\nPostgreSQL, MySQL, Oracle, SQLite" as DB_REL
  database "MongoDB database" as DB_MONGO
}

S_ID --> P_EF
S_OIDC --> P_EF
S_IDS --> P_EF
S_ADMIN --> P_EF
S_AUDIT --> P_EF
S_JOBS --> P_EF
S_BLOB --> P_EF
S_CMS --> P_EF
S_BLOG --> P_EF
S_DOCS --> P_EF

S_ID --> P_MONGO
S_OIDC --> P_MONGO
S_IDS --> P_MONGO
S_ADMIN --> P_MONGO
S_AUDIT --> P_MONGO
S_JOBS --> P_MONGO
S_BLOB --> P_MONGO
S_CMS --> P_MONGO
S_BLOG --> P_MONGO
S_DOCS --> P_MONGO

P_EF --> DB_REL : creates and migrates
P_MONGO --> DB_MONGO : creates collections

note right of S_FW
  Outbox and inbox tables are added to any
  module's own DbContext that opts in
  (IHasEventOutbox / IHasEventInbox),
  not to a schema of their own.
end note

note bottom of P_MONGO
  MongoDB has no migration set in this
  delivery: its collections and indexes are
  declared in AbpMongoDbContext's model builder.
end note

@enduml
```

| Store | Kind | Data manager | Anchor |
|---|---|---|---|
| Identity schema — `AbpUsers`, `AbpRoles`, `AbpClaimTypes`, `AbpOrganizationUnits`, `AbpSecurityLogs`, `AbpLinkUsers`, `AbpUserDelegations`, `AbpSessions` and their join tables | Relational schema | EF Core — `IdentityDbContext` declares eight `DbSet`s (`Users`, `Roles`, `ClaimTypes`, `OrganizationUnits`, `SecurityLogs`, `LinkUsers`, `UserDelegations`, `Sessions`) and calls `builder.ConfigureIdentity()`, bound to the connection string `AbpIdentityDbProperties.ConnectionStringName` | `modules/identity/src/Volo.Abp.Identity.EntityFrameworkCore/Volo/Abp/Identity/EntityFrameworkCore/IdentityDbContext.cs:9-38`; `modules/identity/src/Volo.Abp.Identity.EntityFrameworkCore/Volo/Abp/Identity/EntityFrameworkCore/IdentityDbContextModelBuilderExtensions.cs` |
| Identity collections | Structured document | MongoDB — `AbpIdentityMongoDbContext` plus twelve `Mongo*Repository` classes | `modules/identity/src/Volo.Abp.Identity.MongoDB/Volo/Abp/Identity/MongoDB/AbpIdentityMongoDbContext.cs`; `modules/identity/src/Volo.Abp.Identity.MongoDB/` |
| OpenIddict schema — applications, authorizations, scopes, tokens | Relational schema | EF Core — `OpenIddictDbContext` with four repositories (`EfCoreOpenIddictApplicationRepository`, the authorization, scope and token counterparts) and a concurrency exception handler | `modules/openiddict/src/Volo.Abp.OpenIddict.EntityFrameworkCore/Volo/Abp/OpenIddict/EntityFrameworkCore/OpenIddictDbContext.cs`; `modules/openiddict/src/Volo.Abp.OpenIddict.EntityFrameworkCore/Volo/Abp/OpenIddict/EntityFrameworkCore/OpenIddictDbContextModelCreatingExtensions.cs` |
| OpenIddict collections | Structured document | MongoDB — `OpenIddictMongoDbContext` with the same four repositories in their Mongo form | `modules/openiddict/src/Volo.Abp.OpenIddict.MongoDB/Volo/Abp/OpenIddict/MongoDB/OpenIddictMongoDbContext.cs` |
| IdentityServer schema — clients, api resources, api scopes, identity resources, persisted grants, device flow codes | Relational schema | EF Core — `IdentityServerDbContext` with `ApiResourceRepository`, `ApiScopeRepository`, `ClientRepository`, `DeviceFlowCodesRepository`, `PersistentGrantRepository`, `IdentityResourceRepository` | `modules/identityserver/src/Volo.Abp.IdentityServer.EntityFrameworkCore/Volo/Abp/IdentityServer/EntityFrameworkCore/IdentityServerDbContext.cs`; `modules/identityserver/src/Volo.Abp.IdentityServer.EntityFrameworkCore/Volo/Abp/IdentityServer/EntityFrameworkCore/IdentityServerDbContextModelCreatingExtensions.cs` |
| IdentityServer collections | Structured document | MongoDB — `AbpIdentityServerMongoDbContext` with six `Mongo*Repository` classes | `modules/identityserver/src/Volo.Abp.IdentityServer.MongoDB/Volo/Abp/IdentityServer/MongoDB/AbpIdentityServerMongoDbContext.cs` |
| Permission-management schema — permission grants, permission definitions, group definitions, resource permission grants | Relational schema | EF Core — `PermissionManagementDbContext` with `EfCorePermissionGrantRepository`, `EfCorePermissionDefinitionRecordRepository`, `EfCorePermissionGroupDefinitionRecordRepository`, `EfCoreResourcePermissionGrantRepository` | `modules/permission-management/src/Volo.Abp.PermissionManagement.EntityFrameworkCore/Volo/Abp/PermissionManagement/EntityFrameworkCore/PermissionManagementDbContext.cs`; `modules/permission-management/src/Volo.Abp.PermissionManagement.EntityFrameworkCore/Volo/Abp/PermissionManagement/EntityFrameworkCore/AbpPermissionManagementDbContextModelBuilderExtensions.cs` |
| Setting-management schema — `AbpSettings` and the setting-definition records | Relational schema | EF Core — `SettingManagementDbContext` with `EfCoreSettingRepository` and `EfCoreSettingDefinitionRecordRepository` | `modules/setting-management/src/Volo.Abp.SettingManagement.EntityFrameworkCore/Volo/Abp/SettingManagement/EntityFrameworkCore/SettingManagementDbContext.cs` |
| Feature-management schema — feature values and feature-definition records | Relational schema | EF Core — `FeatureManagementDbContext` with `EfCoreFeatureValueRepository`, `EfCoreFeatureDefinitionRecordRepository`, `EfCoreFeatureGroupDefinitionRecordRepository` | `modules/feature-management/src/Volo.Abp.FeatureManagement.EntityFrameworkCore/Volo/Abp/FeatureManagement/EntityFrameworkCore/FeatureManagementDbContext.cs` |
| Tenant-management schema — `AbpTenants` and tenant connection strings | Relational schema | EF Core — `TenantManagementDbContext` with `EfCoreTenantRepository` | `modules/tenant-management/src/Volo.Abp.TenantManagement.EntityFrameworkCore/Volo/Abp/TenantManagement/EntityFrameworkCore/TenantManagementDbContext.cs` |
| Audit schema — `AbpAuditLogs`, `AbpAuditLogActions`, `AbpEntityChanges`, `AbpEntityPropertyChanges`, `AbpAuditLogExcelFiles` | Relational schema | EF Core — `AbpAuditLoggingDbContext` with `EfCoreAuditLogRepository` and `EfCoreAuditLogExcelFileRepository`; `AuditLog`, `AuditLogAction`, `EntityChange`, `EntityChangeWithUsername`, `EntityPropertyChange`, `AuditLogExcelFile` are the entity types | `modules/audit-logging/src/Volo.Abp.AuditLogging.EntityFrameworkCore/Volo/Abp/AuditLogging/EntityFrameworkCore/AbpAuditLoggingDbContext.cs`; `modules/audit-logging/src/Volo.Abp.AuditLogging.Domain/Volo/Abp/AuditLogging/AuditLog.cs` |
| Audit collections | Structured document | MongoDB — `AuditLoggingMongoDbContext` with `MongoAuditLogRepository` and `MongoAuditLogExcelFileRepository` | `modules/audit-logging/src/Volo.Abp.AuditLogging.MongoDB/Volo/Abp/AuditLogging/MongoDB/AuditLoggingMongoDbContext.cs` |
| Background-jobs schema — `AbpBackgroundJobs`, with a `CompletionTime` column added by a later migration | Relational schema | EF Core — `BackgroundJobsDbContext` with `EfCoreBackgroundJobRepository`; the demo migration set shows the columns (`20260320082618_Initial`, `20260701082002_Added_CompletionTime_To_BackgroundJobs`) | `modules/background-jobs/src/Volo.Abp.BackgroundJobs.EntityFrameworkCore/Volo/Abp/BackgroundJobs/EntityFrameworkCore/BackgroundJobsDbContext.cs`; `modules/background-jobs/app/Volo.Abp.BackgroundJobs.DemoApp/Migrations/` |
| Background-job collections | Structured document | MongoDB — `BackgroundJobsMongoDbContext` with `MongoBackgroundJobRepository` | `modules/background-jobs/src/Volo.Abp.BackgroundJobs.MongoDB/Volo/Abp/BackgroundJobs/MongoDB/BackgroundJobsMongoDbContext.cs` |
| Blob-storing schema — blob containers and blobs as rows | Relational schema | EF Core — `BlobStoringDbContext` with `EfCoreDatabaseBlobContainerRepository` and `EfCoreDatabaseBlobRepository`; a console host carries its own migration set (`20201013055337_Initial`) | `modules/blob-storing-database/src/Volo.Abp.BlobStoring.Database.EntityFrameworkCore/Volo/Abp/BlobStoring/Database/EntityFrameworkCore/BlobStoringDbContext.cs`; `modules/blob-storing-database/host/` |
| CMS Kit schema — blogs, blog posts, pages, menus, tags, entity tags, comments, ratings, reactions, marked items, media descriptors, global resources | Relational schema | EF Core — `CmsKitDbContext` with twelve `EfCore*Repository` classes | `modules/cms-kit/src/Volo.CmsKit.EntityFrameworkCore/Volo/Abp/CmsKit/EntityFrameworkCore/CmsKitDbContext.cs`; `modules/cms-kit/src/Volo.CmsKit.EntityFrameworkCore/Volo/Abp/CmsKit/EntityFrameworkCore/CmsKitDbContextModelCreatingExtensions.cs` |
| CMS Kit collections | Structured document | MongoDB — `CmsKitMongoDbContext` with the same twelve repositories in Mongo form | `modules/cms-kit/src/Volo.CmsKit.MongoDB/Volo/Abp/CmsKit/MongoDB/CmsKitMongoDbContext.cs` |
| Blogging schema — blogs, posts, comments, tags, blog users | Relational schema | EF Core — `BloggingDbContext` with `EfCoreBlogRepository`, `EfCorePostRepository`, `EfCoreCommentRepository`, `EfCoreTagRepository`, `EfCoreBlogUserRepository`; the test app carries 25 migrations from `20180621080811_Added_Blog_And_Post` to `20240404113615_SyncMigrations`, the longest migration record in the delivery | `modules/blogging/src/Volo.Blogging.EntityFrameworkCore/Volo/Abp/Blogging/EntityFrameworkCore/BloggingDbContext.cs`; `modules/blogging/app/Volo.BloggingTestApp.EntityFrameworkCore/Migrations/` |
| Docs schema — projects, documents, project PDF files | Relational schema | EF Core — `DocsDbContext` with `EFCoreDocumentRepository` and `EfCoreProjectRepository`; the web app carries a migration set (`20250411070040_initial` to `20260227074745_ABP10_2`) | `modules/docs/src/Volo.Docs.EntityFrameworkCore/Volo/Docs/EntityFrameworkCore/DocsDbContext.cs`; `modules/docs/app/VoloDocs.EntityFrameworkCore/Migrations/` |
| Docs collections | Structured document | MongoDB — `DocsMongoDbContext` with `MongoDocumentRepository` and `MongoProjectRepository` | `modules/docs/src/Volo.Docs.MongoDB/Volo/Docs/MongoDB/DocsMongoDbContext.cs` |
| Framework outbox and inbox records — `IncomingEventRecord`, `OutgoingEventRecord` | Relational schema | EF Core — added to any module's own `DbContext` that declares `IHasEventOutbox` or `IHasEventInbox`, through `EventOutboxDbContextModelBuilderExtensions` and `EventInboxDbContextModelBuilderExtensions` | `framework/src/Volo.Abp.EntityFrameworkCore/Volo/Abp/EntityFrameworkCore/DistributedEvents/EventOutboxDbContextModelBuilderExtensions.cs`; `framework/src/Volo.Abp.EntityFrameworkCore/Volo/Abp/EntityFrameworkCore/DistributedEvents/OutgoingEventRecord.cs`; `framework/src/Volo.Abp.MongoDB/Volo/Abp/MongoDB/DistributedEvents/MongoDbOutboxConfigExtensions.cs` |
| Scheduler state — Hangfire tables, Quartz `QRTZ_*` tables, TickerQ tables | Relational schema | The scheduler's own store, configured through `AbpHangfireOptions`, `AbpQuartzOptions` and the TickerQ entity-framework integration; the repository supplies the wiring, not the schema | `framework/src/Volo.Abp.HangFire/Volo/Abp/Hangfire/AbpHangfireOptions.cs`; `framework/src/Volo.Abp.Quartz/Volo/Abp/Quartz/AbpQuartzOptions.cs`; `Directory.Packages.props` (`TickerQ.EntityFrameworkCore 10.2.0`) |
| Distributed cache entries | Structured document | Redis, Memory or Hybrid — one cache-item type per consumer (`PersonCacheItem`, `FeatureValueCacheItem`, `SettingCacheItem`, `PermissionGrantCacheItem`, `TenantConfigurationCacheItem`, `PostCacheItem`, `PageCacheItem`, `BlogFeatureCacheItem`) | `framework/src/Volo.Abp.Caching/Volo/Abp/Caching/DistributedCache.cs`; `modules/feature-management/src/Volo.Abp.FeatureManagement.Domain/Volo/Abp/FeatureManagement/FeatureValueCacheItem.cs`; `modules/cms-kit/src/Volo.CmsKit.Domain.Shared/Volo/Abp/CmsKit/Pages/PageCacheItem.cs` |
| Tenant connection-string overrides | Relational schema | EF Core — `TenantConnectionString` rows inside the tenant schema, resolved at runtime by `MultiTenantConnectionStringResolver` | `modules/tenant-management/src/Volo.Abp.TenantManagement.Domain/Volo/Abp/TenantManagement/TenantConnectionString.cs`; `framework/src/Volo.Abp.MultiTenancy/Volo/Abp/MultiTenancy/MultiTenantConnectionStringResolver.cs` |
| Generated-solution databases | Relational schema and structured document | The templates: each generated solution gets its own `DbContext` (or Mongo context) plus an initial migration, and a DbMigrator that applies it | `templates/app/aspnet-core/src/MyCompanyName.MyProjectName.EntityFrameworkCore/Migrations/20260220031648_Initial.cs`; `templates/app/aspnet-core/src/MyCompanyName.MyProjectName.DbMigrator/`; `templates/module/aspnet-core/src/MyCompanyName.MyProjectName.EntityFrameworkCore/` |
| Benchmark databases | Relational schema | EF Core — two throwaway solutions with one `BookDbContext` each, created to measure ABP against plain ASP.NET Core | `test/AbpPerfTest/AbpPerfTest.WithAbp/EntityFramework/BookDbContext.cs`; `test/AbpPerfTest/AbpPerfTest.WithoutAbp/EntityFramework/BookDbContext.cs` |

Three facts about this data decide how Excavation reads it. First, the module schemas are independent: each module owns its `DbContext`, its connection-string name and, where it has one, its migration set, so a generated application composes as many databases as it has modules with separate connection strings. Second, MongoDB has no migration concept in this delivery — the collections and their indexes are declared in the `AbpMongoDbContext` model builder, so the Mongo and EF Core paths are not equally versioned. Third, the table names are written down in exactly one document, `docs/en/modules/database-tables.md`, and that document also describes Pro-module tables (`Saas*`, `Pay*`, `Frm*`, `Gdpr*`, `Fm*`, `Chat*`, `AbpLanguages`) whose definitions are not in this delivery — it is the only record of tables this repository does not carry.

## Documentation
The delivery carries 5,436 files under `docs/`, of which 5,433 are the English documentation site in `docs/en/`. Two documents govern how a change reaches it — `.iari/README.md` for the owner's own brief and `docs/CONTRIBUTING.md` for this project's contract — and everything else is evidence about the existing system, read but not edited.

Three facts decide how the rest of the documentation is read. The owner's brief is one sentence of 47 bytes naming the maintainer and the subsystem he maintains; it states no goal, scope, go-live criterion or exclusion (AN-019). The site documents a product larger than the delivery, and it does so **declaredly**: `docs/en/modules/index.md` marks every Pro module with a `(Pro)` suffix and its own page, and `docs/en/suite/index.md` opens with its licence requirement — so a Pro page is not a claim that its code is here. What the site does not declare is which of its own lists disagree with the tree: the module index is wrong in six ways against `modules/` (AN-016), and `docs/en/studio/index.md` describes a desktop application with no licence line, no source pointer and no statement of absence (AN-002). And the site carries its own editorial residue — a `_deleted/` folder of 14 retired pages, a redirect stub, four design source files, and three files of working notes under `docs/en/studio/` (AN-012).

```plantuml
@startuml
title Documentation of the delivered system — what it covers, and whether the code agrees

skinparam componentStyle rectangle
skinparam packageStyle rectangle

package "Owner's brief and the project contract" {
  component [".iari/README.md\n47 bytes: the maintainer"] as D_BRIEF
  component ["docs/CONTRIBUTING.md\nproject contract, this process"] as D_CONTRACT
  component ["CONTRIBUTING.md\ndocs/en/contribution/index.md\ndocs/en/contribution/angular-ui.md\nnpm/ng-packs/CONTRIBUTING.md\nowner's guides, pointer line added"] as D_OWNER
}

package "The docs site — docs/en, 5,433 files" {
  component ["index.md, get-started, framework,\nmodules, ui-themes, solution-templates,\ntutorials"] as D_SITE
  component ["low-code, studio, suite, cli"] as D_TOOLS
  component ["release-info: release notes,\n68 migration guides, versioning index,\npackage-version-changes"] as D_RELEASE
  component ["others: licence comparison,\npenetration test, kb, basic.md stub"] as D_OTHER
  component ["Blog-Posts 678, Community-Articles 2074,\n_deleted 14, _resources 4, images 893"] as D_ARCHIVE
}

package "Per-project and per-package prose" {
  component ["README.md, NuGet.md, LICENSE.md,\nSECURITY.md, CODE_OF_CONDUCT.md"] as D_ROOT
  component ["modules/README.md, per-module\nREADME.md and NuGet.md"] as D_MODULES
  component ["npm/ng-packs/README.md,\nguides/*, CONTRIBUTING.md"] as D_NPM
  component ["ai-rules/*.mdc 19 plus the same\n18 rule names under .agents/ and .claude/"] as D_AI
}

package "Code the documentation describes" {
  component ["framework/src\n5,993 files"] as C_FW
  component ["modules/\n5,305 files, 18 modules"] as C_MOD
  component ["npm/ng-packs\n1,544 files"] as C_NPM
  component ["templates/\n1,463 files"] as C_TPL
}

D_SITE --> C_FW : architecture, DDD, modularity
D_SITE --> C_MOD : one page per module
D_TOOLS --> C_TPL : how a template is created and run
D_MODULES --> C_MOD
D_NPM --> C_NPM
D_AI --> C_TPL : carried into new solutions
D_RELEASE --> C_FW : per release

D_SITE -[#red]-> C_MOD : module index names 6 modules wrongly
D_TOOLS -[#red]-> C_FW : schemas at 10.8, versioning index at 10.x
D_ROOT -[#red]-> C_FW : SECURITY.md stops at 7.x

note right of D_ARCHIVE
  _deleted/ (14 pages), basic.md, _resources/
  (4 design sources) and three working notes are
  in the tree but describe what the site no
  longer serves.
end note

note bottom of D_BRIEF
  The owner's brief states who maintains the
  delivery and nothing about goals, scope or
  go-live criteria.
end note

@enduml
```

| Document | Useful for | How up to date | Anchor |
|---|---|---|---|
| `.iari/README.md` | The owner's brief, in full: "I'm Jose A. I maintain the ABP core framework." One sentence; it names the maintainer and the subsystem (`ABP core framework`) and states no goal, scope, go-live criterion or exclusion. It is the whole of what the owner declared about this delivery. | Current | `.iari/README.md` (47 bytes, sha `5fda896`) |
| `README.md` (repository root) | The front door: what ABP is, the five routes into the getting-started material, the feature list, the example modules, the three tools, the support links. Its build badge targets `build-and-test.yml`, a workflow that exists in `.github/workflows/`. | Current | `README.md`; `.github/workflows/build-and-test.yml` |
| `CONTRIBUTING.md` (repository root) | Four lines: the pointer line added on 2026-12-03, then the owner's own two lines sending the reader to `docs/en/contribution/index.md`. | Current | `CONTRIBUTING.md`; commits `f8855e3`, `46f25ff` |
| `docs/CONTRIBUTING.md` | The project's contribution contract, written by the Process Engineer: the label vocabulary, the change path with its six review checks (trace, conventions, tests, scope, the record, state-not-opinion), the pointers to `.editorconfig`, `Directory.Packages.props`, `global.json` and the owner's guides, and the section that records the owner's own rules verbatim. Not evidence about the system; it is this process's own file. | Current | `docs/CONTRIBUTING.md`; commits `7472dfd`, `46f25ff` |
| `docs/en/contribution/index.md` | How the owner asks a contributor to work: discuss on a GitHub issue first, build once with `build/build-all.ps1 -f`, change with its tests, `abp translate -c <culture>` then `-a` for localization, pull request last. | Current | `docs/en/contribution/index.md`; `build/build-all.ps1` |
| `docs/en/contribution/angular-ui.md` | The only place the local run procedure is written down: SQL Server and Redis containers, the `DbMigrator`, `abp install-libs`, then the Nx `dev-app` under `npm/ng-packs/apps/dev-app` with local references to `npm/ng-packs/packages`. Every path it names exists in the tree. | Current | `docs/en/contribution/angular-ui.md`; `npm/ng-packs/apps/dev-app/`; `templates/app/aspnet-core/src/` |
| `npm/ng-packs/CONTRIBUTING.md` | The commit-message format for the Angular workspace: header `type(scope): subject`, the ten types, the 100-character limit, `BREAKING CHANGE:`. Its scope list names eight packages — `core`, `theme-shared`, `theme-basic`, `identity`, `tenant-management`, `feature-management`, `permission-management`, `setting-management` — while `npm/ng-packs/packages/` now holds fifteen, among them `account`, `account-core`, `cms-kit`, `components`, `oauth`, `schematics` and `generators`. | Outdated | `npm/ng-packs/CONTRIBUTING.md`; `npm/ng-packs/packages/` |
| `ai-rules/README.md` with `ai-rules/**/*.mdc` (19 files) | The ABP-specific rules copied into a generated solution: `common/` (9 — core, DDD patterns, application layer, authorization, multiple-tenancy, infrastructure, dependency rules, development flow, CLI commands), `ui/` (3), `data/` (2), `testing/` (1), `template-specific/` (3), each with the `description`/`globs`/`alwaysApply` frontmatter. Eighteen of the same rule names appear a second and third time as `.agents/skills/*/SKILL.md` and `.claude/skills/*/SKILL.md`. | Current | `ai-rules/`; `.agents/skills/`; `.claude/skills/` |
| `docs/en/index.md` | Landing page of the documentation site: the UI options (React, MVC/Razor Pages, Blazor, Angular, React Native, MAUI), the database providers, the four architectural pillars, the cross-cutting concerns, the three tools, the templates, the modules, the books. | Current | `docs/en/index.md` |
| `docs/en/docs-params.json` and `docs/docs-langs.json` | The parameter sets the documentation site substitutes into a page: `UI` (6 values, now including `BlazorWebApp` and `MAUIBlazor`), `BlazorUI` (Blazorise, MudBlazor, dependent on `UI`), `DB` (EF, Mongo), `Tiered`, `Architecture` (Monolith, Tiered, Microservice); and the single site language, `en`. The `UI` values match the template families delivered under `templates/`. | Current | `docs/en/docs-params.json`; `docs/docs-langs.json`; `templates/app/`, `templates/app-nolayers/`, `templates/module/` |
| `docs/en/framework/` (443 files) | The reference for the framework itself: `architecture/` (36 — DDD, modularity and module extension, multi-tenancy, microservices, best practices), `fundamentals/` (19 — DI, options, configuration, caching, authorization, exception handling, localization, logging, validation), `infrastructure/` (71 — event bus, background jobs and workers, audit logging, BLOB storing, settings, features, distributed locking, text templating, AI), `data/` (13 — EF Core and its providers, MongoDB, Dapper, MemoryDb), `api-development/` (11), `ui/` (291 — Angular 174, MVC 65, Blazor 32, React 10, React Native 6, MAUI 1), `dapr/`, `real-time/signalr.md`. | Current | `docs/en/framework/` |
| `docs/en/modules/index.md` | The delivery's own list of its application modules, and the convention the whole site follows for the licensed ones: every Pro module carries a `(Pro)` suffix and its own page, so a Pro page is declared rather than implied. Read in full, it is wrong in six ways against `modules/`: five delivered modules are absent (`basic-theme`, `blogging`, `blob-storing-database`, `client-simulation`, `users`) and one listed module, Operation Rate Limiting, has no folder under `modules/` and no package under `framework/src/`. | Contradicted by the code | `docs/en/modules/index.md`; `modules/` (18 folders); `modules/client-simulation/`; `modules/basic-theme/`; `modules/blogging/`; `modules/blob-storing-database/`; `modules/users/`; `docs/en/modules/operation-rate-limiting.md` |
| `docs/en/modules/audit-logging.md` (free) and `docs/en/modules/audit-logging-pro.md` (Pro) | The free page documents only what `modules/audit-logging/` ships — the `IAuditingStore` implementation, `AuditLog` with its `EntityChange` and `AuditLogAction` collections, `IAuditLogInfoToAuditLogConverter`, the truncation rules, the two providers and their tables — and describes no screens, which matches the module having no UI project. The Pro page carries every screen: the audit-log list and detail modal, the entity-change list, the change-details and full-history modals, Excel export over 1,000 records as a background job, the settings tab, and the two widgets. The split is stated on both pages. | Current | `docs/en/modules/audit-logging.md`; `docs/en/modules/audit-logging-pro.md`; `modules/audit-logging/src/` (Domain, Domain.Shared, EntityFrameworkCore, MongoDB, Installer) |
| `docs/en/modules/database-tables.md` | The only place the per-module table names are written down — `AbpAuditLogs`, `AbpBackgroundJobs`, `Blg*`, `Cms*`, `Docs*`, `AbpFeature*`, `AbpSettings`, `AbpTenants`, `AbpUsers`/`AbpRoles`/`AbpOrganizationUnits`, `IdentityServer*`, `OpenIddict*`, plus the Pro-module tables (`Saas*`, `Pay*`, `Frm*`, `Gdpr*`, `Fm*`, `Chat*`, `AbpLanguages`). Each table carries its purpose and its foreign keys. The free-module sections can be checked against `modules/*/src/**/EntityFrameworkCore/*DbContextModelCreatingExtensions.cs`; the Pro-module sections describe tables whose definitions are not in this delivery. | Current | `docs/en/modules/database-tables.md`; `modules/*/src/` |
| `docs/en/modules/chat.md` | The fullest statement of a real-time surface in the documentation: the hub path `/signalr-hubs/chat`, the `ChatMessageEto` / `ChatDeletedMessageEto` / `ChatDeletedConversationEto` triple with the three SignalR client methods behind them, the `IRealTimeChatMessageSender` pair, the settings and their defaults, and the four tables. The page is a Pro page — the module index lists Chat with a `(Pro)` suffix — and the source of `Volo.Chat` is not in `modules/` | Current | `docs/en/modules/chat.md`; `docs/en/modules/index.md`; `modules/` (no `chat` folder) |
| `docs/en/low-code/` (42 files) | The metadata model behind the dynamic admin screens, and a licensed module: the page opens "You must have an ABP Team or a higher license to use this module" and describes enabling it from ABP Studio. It names the descriptor set (entity, property, relation, enum, page, form, dashboard, permission, endpoint, event handler, background job, background worker), the designer workflow, the runtime services (`DynamicEntityAppService`, `DynamicPageAppService`, `DynamicEntityUIAppService`, `DynamicPermissionDefinitionProvider`, `CustomEndpointExecutor`), the `/api/low-code/pages/{pageName}/...` endpoints and the import and export limits. No low-code package exists under `framework/src/` and no low-code folder under `modules/` — declared, not concealed. What the page does not reconcile is `schemas/low-code/manifest.json`, which publishes `"version": "10.8"` and a `publicBaseUrl` under `rel-10.8` while `global.json` pins SDK `11.0.100` and `latest-versions.json` tops out at `11.0.1` | Current (the schemas it points at are not: AN-001) | `docs/en/low-code/index.md`; `schemas/low-code/manifest.json`; `global.json`; `latest-versions.json`; `framework/src/`; `modules/` |
| `docs/en/studio/` (178 files) | ABP Studio — a cross-platform desktop application that is not delivered in this repository: installation, concepts, solution explorer, solution runner, Kubernetes profiles, application monitoring, AI agent, AI testing, custom commands, version mapping. Its index page (831 bytes) describes the tool and moves straight to installation: no licence line, no source pointer, no statement that the code is elsewhere, unlike `docs/en/suite/index.md`. Three of its files are working notes rather than documentation: `_notes.md` (a screenshot re-take list), `_planning.md` (an open checklist) and `_notes-quick-start-microservice.md`. | Outdated | `docs/en/studio/index.md`; `docs/en/studio/`; `docs/en/studio/_notes.md`; `docs/en/studio/_planning.md`; `docs/en/studio/_notes-quick-start-microservice.md` |
| `docs/en/suite/` (17 files) | ABP Suite — the code generator, documented as a .NET Core global tool: installation, solution and module creation, CRUD generation, master-detail and many-to-many generation, template editing, package updates, and the Blazor component-library detection that routes `Frontend.Blazor.*` names to their MudBlazor variants. Its source is not in this repository and its index page declares both the licence requirement and the install path, so its absence is stated rather than implied. | Current | `docs/en/suite/index.md`; `docs/en/suite/` |
| `docs/en/release-info/release-notes.md` | The only changelog kept in the repository: 33 releases from 2.7 to 11.0 (2026-11-19), major features only, each release naming what it upgraded (.NET, Angular, OpenIddict, Blazorise, MudBlazor) and what it removed. The newest entry matches `latest-versions.json` (`11.0.1`) and `global.json` (`11.0.100`). | Current | `docs/en/release-info/release-notes.md`; `latest-versions.json`; `global.json` |
| `docs/en/release-info/index.md` | The versioning and support policy: `major.minor.patch`, one major a year aligned to .NET, 2–4 minors, patches every 2–4 weeks, a two-year lifecycle (Active then LTS), the deprecation policy, the breaking-change policy, the one-major-at-a-time update path. Its release-schedule table still lists only `^10.0.0 Active` and `^9.0.0 LTS`, while 11.0 has shipped. | Outdated | `docs/en/release-info/index.md`; `docs/en/release-info/release-notes.md` |
| `docs/en/release-info/migration-guides/` (68 files) | One guide per version transition from `2.9.x → 3.0` to `10.x → 11.0`, plus the framework-specific ones (`identityserver-to-openiddict`, the `openiddict-*` set, `blazorise-2-0-migration`, `AutoMapper-To-Mapperly`, `MongoDB-Driver-2-to-3`, `jQuery-3-to-4`). The index's newest entry, `abp-11-0.md`, is present in the folder. | Current | `docs/en/release-info/migration-guides/` |
| `docs/en/package-version-changes.md` | The dependency ledger, newest block first: `11.1.0-rc.1` moves `ModelContextProtocol` to `1.1.0` and adds `Microsoft.Extensions.AI.Abstractions 10.3.0` and `ModelContextProtocol.AspNetCore 1.1.0` under PR `#26564`; `11.0.0-rc.1` moves 70+ packages to `11.0.0`; `10.8.0-rc.1` adds `Elastic.Clients.Elasticsearch` and `PDFsharp` and removes `NEST`, `Polly`/`Polly.Extensions.Http` and `itext7`. The `#26564` merge and the `Volo.Abp.AgentTools*` packages are both in the tree. | Current | `docs/en/package-version-changes.md`; commit `4c9fce6`; `framework/src/Volo.Abp.AgentTools/` |
| `docs/en/get-started/` (169 files) | One page per template family — single-layer, layered application, microservice, empty ASP.NET Core, MAUI, WPF, console — with the prerequisites (`pre-requirements.md`: .NET SDK, EF Core CLI, Node.js v20.11+, Yarn Classic, Docker, PowerShell, and Helm with NGINX Ingress and mkcert for microservice) and 160 images. | Current | `docs/en/get-started/`; `templates/` |
| `docs/en/solution-templates/` (232 files) | The structure guide for each template: `layered-web-application` (53 — authentication, background jobs and workers, BLOB storing, CORS, database configuration, DbMigrator, five deployment targets, Helm, health checks, logging, multi-tenancy, `main-components.md`, Swagger), `single-layer-web-application` (33), `microservice` (129 — gateways, distributed events, cache and locking, Aspire, gRPC, HTTP calls, monitoring, Helm), `application-module` (10), `modular-monolith`, `modern-vs-classic`, `guide.md`. | Current | `docs/en/solution-templates/` |
| `docs/en/deployment/` (8 files) | Running the delivered system outside a developer machine: clustered environment, production configuration, OpenIddict configuration, forwarded headers, SSL, distributed microservice deployment, optimization. | Current | `docs/en/deployment/`; `deploy/` |
| `docs/en/cli/` (4 files) | ABP CLI — the one tool whose source is here: `framework/src/Volo.Abp.Cli` carries the `Program.Main` entry, and `framework/src/Volo.Abp.Cli.Core` holds 316 files, with 54 commands under `Commands/` and the template generators under `ProjectBuilding/`. The folder documents the new command and its samples, the build command, and the differences from the older CLI. | Current | `docs/en/cli/`; `framework/src/Volo.Abp.Cli/Volo/Abp/Cli/Program.cs`; `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/Commands/` |
| `docs/en/ui-themes/` (55 files) | The theming system: `basic-theme/`, `lepton/`, `lepton-x/` (47 — Angular and Blazor customisation, source files, variations), `lepton-x-lite/` (4 — the theme the free templates use). `modules/basic-theme/` is delivered here; Lepton and LeptonX are not. | Current | `docs/en/ui-themes/`; `modules/basic-theme/` |
| `docs/en/tutorials/` (433 files) | The worked examples: `book-store` (151 files, ten parts, MVC, Blazor and Angular plus the mobile options), `book-store-with-abp-suite` (39), `microservice` (120, seven parts), `modular-crm` (108), `todo` (11, layered and single-layer). | Current | `docs/en/tutorials/` |
| `docs/en/samples/` and `docs/en/others/why-abp-platform.md` | The sample solutions named but not delivered (`easy-crm`, `eshop-on-abp`, `microservice-demo`, `elsa-workflows-demo`) and the positioning page. | Current | `docs/en/samples/`; `docs/en/others/why-abp-platform.md` |
| `docs/en/others/free-licenses-vs-pro-licenses.md` | The free-versus-commercial comparison: framework, startup templates, the module-by-module tables, ABP CLI versus ABP Suite, the themes, support. The prose has been damaged — the vendor name is stripped wherever it was used as a noun, so it reads "The ABP is not a replacement for the ABP" and "the major differences between the open-source ABP and the ABP version", and its column headers are "Open Source ABP Project" and "ABP". | Outdated | `docs/en/others/free-licenses-vs-pro-licenses.md` |
| `docs/en/others/penetration-test-report.md`, `docs/en/others/aspnet-boilerplate-migration-guide.md`, `docs/en/others/aspnet-zero-vs-abp.md` | The security-review record and the two ASP.NET Boilerplate migration pages. | Current | `docs/en/others/` |
| `docs/en/kb/` (4 files) | Four known-issue notes: the admin-user login failure, when to use a distributed cache server, the Windows path-length fix, and the index. | Current | `docs/en/kb/` |
| `SECURITY.md` (repository root) | The disclosure route — do not post publicly, write to `security@abp.io`, patches for critical vulnerabilities within a week — and a supported-version table reading `7.x.x` supported and `< 7.0.0` unsupported, while the delivery ships `11.0.1`. | Contradicted by the code | `SECURITY.md`; `latest-versions.json`; `global.json` |
| `LICENSE.md`, `CODE_OF_CONDUCT.md`, `NuGet.md` and the per-package `NuGet.md` files | The licence the framework is distributed under (LGPL-3.0 with its additional permissions), the Contributor Covenant v2.0 reference, and the package-page blurb reproduced per package (key features, supported providers, supported UI frameworks, the commercial pointer). | Current | `LICENSE.md`; `CODE_OF_CONDUCT.md`; `NuGet.md`; `modules/*/NuGet.md` |
| `modules/README.md` | Three lines: these modules are free and open source, and the module-architecture and installer-project guide is at `docs/en/framework/architecture/modularity/installer-projects.md`, which is present. | Current | `modules/README.md` |
| `npm/ng-packs/README.md` and `npm/ng-packs/guides/` (`DEVELOPMENT_GUIDE.md`, `CMS_KIT_ANGULAR_STRUCTURE.md`, `QUICK_REFERENCE.md`) | The Angular package conventions the kept code follows: kebab-case files, PascalCase classes, `OnPush`, signal `input()`/`output()`/`model()`, the `src/lib/` folder layout, and the CMS Kit package's own structure. Read as evidence; `docs/CONTRIBUTING.md` cites them rather than restating them. | Current | `npm/ng-packs/README.md`; `npm/ng-packs/guides/` |
| `docs/en/_deleted/` (14 files), `docs/en/basic.md`, `docs/en/_resources/` (4 files) | Retired getting-started pages (`getting-started.md` and its setup, create and run companions for both solution shapes, `bootstrap-modules.md`, the React Native getting-started pair) still present in the published tree; `basic.md`, a one-line stub that forwards to `framework/ui/mvc-razor-pages/basic-theme.md`; and four design source files (`Diagrams.docx`, `Diagrams.pptx`, `ddd-microservice-simple.psd`, `ui-db-options.psd`) that no page references. | Outdated | `docs/en/_deleted/`; `docs/en/basic.md`; `docs/en/_resources/` |
| `docs/en/Blog-Posts/` (678 files) | One folder per release or event from 2018 to 2026, each with its `Post.md` and images: the announcement record of when each capability of this system landed and what it replaced. Historical evidence, not documentation of the current system. | Outdated | `docs/en/Blog-Posts/` |
| `docs/en/Community-Articles/` (2,074 files) | Third-party articles and walkthroughs, 2018 to 2026. Evidence of how the system is used and where its users get stuck; never authoritative about what the system does. | Outdated | `docs/en/Community-Articles/` |
| `docs/en/images/` (893 files) | The shared screenshot set the pages reference (`abp-overall-diagram.png`, and the account, identity, SaaS, CMS Kit and payment screen sets). | Current | `docs/en/images/` |

## History
The repository is in a release-hardening window, and the commit record says so in its own words. Between 2026-11-17 and 2026-12-02, `framework/src` took 50 commits and `modules/` took 50 between 2026-11-19 and 2026-12-02; nearly all of them are fixes, and the ones that are not are the Agent Tools feature and version bumps. The single most repeated subject across both trees is a security review: `2e23fc4` "Fix security issues found in a framework and module review (#26514)" (2026-11-30), followed by a sequence of narrower follow-ups on the same themes — authorization on inherited service methods (`543614a`, `f4d0d77`), audit attributes on inherited methods (`e6b7c4d`, `03c4e09`), tenant and soft-delete filters on derived entities (`bd8b11f`), request-culture validation (`e64b8b1`), and a dozen OpenIddict cache-consistency fixes (`036cfe9`, `8af28e8`, `e87fd88`, `b3bcc8f`, `0d3c013`, `d1f0575`, `1be9e9c`, `47fba8e`). A long-lived system that spends two weeks on cache-coherence and inheritance-semantics defects is telling you where its complexity actually lives.

```plantuml
@startuml
title Commit activity by area, and what the subjects say was being changed

skinparam componentStyle rectangle
skinparam packageStyle rectangle

package "Reading window 2026-11-17 .. 2026-12-02" {

  component "framework/src\n50 commits over 16 days" as A as "framework/src\n50 commits / 16 days\nUnstable" {
  }
  component "modules/\n50 commits over 14 days" as B as "modules/\n50 commits / 14 days\nUnstable" {
  }
  component "docs/en\n40 commits over 9 days" as C as "docs/en\n40 commits / 9 days\nFollows code\nclosely" {
  }
  component "npm/ng-packs/packages\n50 commits over 5 months" as D as "npm/ng-packs/packages\n50 commits / 5 months\nSteadier, cadence-driven" {
  }
  component "templates/\n12 commits over 2 months" as E as "templates/\n12 commits / 2 months\nVersion-bump driven" {
  }
}

package "What the subjects are about" {
  component "Security hardening\n#26514 and 20+ follow-ups:\nauthorization inheritance, audit\ninheritance, culture validation,\nOpenIddict cache consistency,\nCMS Kit sorting and XSS" as T1
  component "One new feature\nAgent Tools, PR #26564\n(4c73cf0, 4c9fce6, 94...)" as T2
  component "Version bumps and release\nUpdate_NPM_Packages repeated\n.NET 11 RC 3 → 11.0.0\nAngular 22, ngx-datatable" as T3
  component "OpenIddict / Identity\nstability fixes\nconcurrency stamp, entity cache,\ntoken revoke, shared users" as T4
  component "Migration-guide updates\nwritten alongside the fixes\n(11.0 guide, security notes)" as T5
}

A --> T1
B --> T1
B --> T4
A --> T2
B --> T2
A --> T3
D --> T3
E --> T3
C --> T1
C --> T5

note bottom of A
  The framework and the modules move
  together: nearly every security fix
  lands in both trees in the same PR.
end note

@enduml
```

| Area | Commits read and period | What was removed or reworked | Reading | Commits |
|---|---|---|---|---|
| `framework/src` | 50 commits, 2026-11-17 to 2026-12-02 (16 days; older history exists beyond them) | Authorization and audit semantics on inherited service methods (reworked twice: `e6b7c4d` then `03c4e09`; `f4d0d77` then `543614a`); tenant and soft-delete filters extended to derived entities (`bd8b11f`); async interception gained `ValueTask` support (`3f5f367`) and async-enumerable interception arrived whole (`b8d92be`, `2ed4572`); the jQuery-migrate dependency was dropped and select2 upgraded to 4.2.0, with an RTL workaround removed then a direction lookup restored (`4bd8c9d`, `fe517a4`, `c97cf30`); `MvcCachedApplicationConfigurationClient` stopped caching another user's configuration (`8c6e3a1`); client credentials now need an explicit opt-in (`fc74e92`); `install-libs` was reworked across five commits (`15f9fc0`, `060ac1e`, `bfc3873`, `788a12e`) | Unstable | `2e23fc4`, `543614a`, `03c4e09`, `f4d0d77`, `e6b7c4d`, `bd8b11f`, `3f5f367`, `b8d92be`, `2ed4572`, `fc74e92`, `8c6e3a1`, `4c73cf0`, `4c9fce6`, `bcae0b4`, `fe517a4`, `c97cf30`, `e64b8b1`, `789c03a`, `0535468` |
| `modules/` | 50 commits, 2026-11-19 to 2026-12-02 (14 days; older history exists beyond them) | The OpenIddict module was reworked repeatedly on one theme — cache coherence with the database: tokens removed from the entity cache on revoke and delete, no cache reads inside transactions, no cache write on `FindAsync`, a concurrency-stamp check added to the token and authorization stores, bulk Mongo revoke made transactional (`036cfe9`, `47fba8e`, `8af28e8`, `e87fd88`, `b3bcc8f`, `0d3c013`, `d1f0575`, `1be9e9c`); CMS Kit took nine consecutive fixes for sorting allow-lists, XSS in comment tooltips, regex backtracking in content widgets, cache invalidation after the unit of work, and hidden unauthorized menu items (`0c3cbe4`, `9792cf8`, `5edfbab`, `5092e24`, `d29f6bb`, `e8aef94`, `1248c22`, `404aeae`, `0948902`); Blogging stopped rendering unsanitized post HTML and hid unpublished posts (`55fcab1`, `f319a0c`); Docs changed PDF generation from GET to POST and cached languages per version (`ac87993`, `adb6c57`, `d5ca8af`); shared-user sign-in was fixed after password login (`bae033d`); the email fields are now restored when a change-email fails (`7116a6c`) | Unstable | `036cfe9`, `47fba8e`, `8af28e8`, `e87fd88`, `d1f0575`, `1be9e9c`, `b6457cc`, `bae033d`, `7116a6c`, `0c3cbe4`, `9792cf8`, `5edfbab`, `5092e24`, `d29f6bb`, `e8aef94`, `1248c22`, `404aeae`, `55fcab1`, `f319a0c`, `ac87993`, `adb6c57`, `d5ca8af`, `214fa11` |
| `docs/en` | 40 commits, 2026-11-24 to 2026-12-03 (9 days; older history exists beyond them) | Nothing removed that the reader can see; the tree is all addition and correction. The pattern is that documentation moves *with* the code in the same session: `24f4e61` "Document security constraints and update the 11.0 migration guide" lands beside `e5c1cd7` and `750c3a2`; `03bda67` documents a unit-of-work cache-key change the same day the framework changed it; `ed4ecba` adds Agent Tools documentation the day the feature merged; `5bb22f3` and `25416fe` are automated package-version ledger updates. Two commits are this process's own (`f8855e3`, `46f25ff`) and are not the system's history | Stable, but continuously corrected — the currency defects recorded in Documentation are stale *content*, not stale *editing* | `24f4e61`, `03bda67`, `d7296a8`, `ed4ecba`, `43f7a1f`, `6ea3c5f`, `5bb22f3`, `25416fe`, `bcae0b4`, `826b964`, `cd4a2ff` |
| `npm/ng-packs/packages` | 50 commits, 2026-07-24 to 2026-12-02 (over five months; older history exists beyond them) | The Angular workspace moved on a slower, release-driven cadence: `efb5579` upgrades the UI dependencies to Angular 22 and adjusts the `ngx-datatable` usage, and the same commit's `ngx-datatable` work is still being corrected at `6d81960` and `677eb6d`; `ng.oauth` was reworked across four commits into memory-token storage with a multi-tab sign-out fix (`d87f15e`, `e71fc63`, `d9c17cd`, `47ba87c`); proxy generation gained an API-version parameter (`f077249`, `60aac57`) and package-scoped DTO imports (`993fbb6`); the schematics gained a `serviceType` option on `proxy-remove` (`cc1c5bf`); `Update_NPM_Packages` recurs as the single most frequent subject — roughly one commit in four | Consolidating | `efb5579`, `6d81960`, `677eb6d`, `d87f15e`, `e71fc63`, `d9c17cd`, `47ba87c`, `f077249`, `60aac57`, `993fbb6`, `cc1c5bf`, `716ed80`, `d91ba48`, `6e433f4`, `909d615` |
| `templates/` | 12 commits, 2026-10-06 to 2026-12-02 (two months; older history exists beyond them) | The .NET 11 upgrade walked through RC 2, RC 3 and the 11.0.0 release in three steps (`8e094e8`, `89e91fe`, `ba92c3e`), with `0f62f2a` closing the gaps the upgrade left; the remaining commits are `Update_NPM_Packages` (`eaf1e43`, `d149499`, `45abbcd`, `d76fb66`, `3471a09`, `c68e856`) | Stable outside release bumps | `8e094e8`, `89e91fe`, `ba92c3e`, `0f62f2a`, `eaf1e43`, `d149499`, `45abbcd`, `d76fb66`, `3471a09`, `c68e856` |
| `build/`, `.github/`, `deploy/` | Read from the whole-repository commit list only (20 commits, 2026-12-02 to 2026-12-03) — no path-scoped commit list was taken for these folders | Not read: the whole-repository window covers two days, which is too short to read these folders by. `auto-merge-forward` merges dominate the two days | Not read — no reading recorded, because the window is too short to read stability from | `39d73b1`, `b42f98c`, `e31c3a6`, `e8c2610`, `33cac91` (merge-forward, whole-repository list) |
| `tools/`, `test/`, `schemas/`, `source-code/`, `ai-rules/` | Not read — no path-scoped commit list was taken in this iteration's budget | Not read | Not read — History is not known for these, and is not guessed | — |

One thing the history changes about the reading. The two weeks read here are not a normal period: they are the hardening of a release branch, and `auto-merge-forward` commits — merging `rel-11.0` down into `dev`, or `rel-10.7` up into `rel-11.0` — account for a large share of the merge rows in every window. A reading of "unstable" taken from these 50 commits is a reading of a release being stabilised, not of a system in trouble; the areas that carry the same fixes release after release are the ones to watch in Excavation, and the OpenIddict cache is the clearest example, with eight commits on one theme in nine days.

## Anomalies
Nineteen anomalies. Five are things the delivery does not contain but its own list of contents says it does — the starkest being `docs/en/modules/index.md`, which omits five of the eighteen delivered modules and lists one module that is not delivered. Three are documents the code contradicts. Two are areas whose commit record or configuration shows them being reworked on one theme. Five are single entities that stand far from the rest of this system and are not obviously wrong, only unusual. Four are packaging and hygiene residue. One is the owner's brief itself: it states nothing the delivery can be measured against, which is why Priorities rests on code weight and commit activity rather than on what the owner said matters.

The free-versus-licensed split of the module documentation is **not** an anomaly: `docs/en/modules/index.md` marks every Pro module with a `(Pro)` suffix and its own page, and the free page for each module describes only what ships in `modules/`. An earlier reading of this table treated that split as an absence; it was wrong and is corrected here.

```plantuml
@startuml
title Anomalies of the delivery — grouped by kind, with the area each lands on

skinparam componentStyle rectangle
skinparam packageStyle rectangle

package "Missing from the delivery — code or a delivery list naming what is not here" {
  component "AN-001\n50 low-code schemas ship at 10.8;\nthe licensed module they describe is not here" as AN001
  component "AN-002\nstudio/ documents a desktop tool\nwith no statement of absence" as AN002
  component "AN-008\nmicroservice templates inside the CLI,\nnot under templates/" as AN008
  component "AN-016\nmodule index omits five delivered modules\nand lists one that is not delivered" as AN016
  component "AN-017\nsmtp-prober-email-sender.exe,\nno source anywhere" as AN017
}

package "Document contradicted by the code" {
  component "AN-003\nSECURITY.md supports 7.x,\nthe delivery ships 11.0.1" as AN003
  component "AN-004\nrelease-schedule table\nstops at 10.0" as AN004
}

package "Unstable area — read from the commit record" {
  component "AN-006\nOpenIddict entity cache,\n8 commits in 9 days" as AN006
  component "AN-009\nAngular test harness doubled:\n13 packages carry jest and vitest" as AN009
}

package "Exceptional entity" {
  component "AN-005\nIdentityServer4 4.1.2 still\na first-class build target" as AN005
  component "AN-007\nMySql.EntityFrameworkCore\n11.0.0-preview in a shipping package" as AN007
  component "AN-010\nfive copies of the flag-icon set,\n1,349 files" as AN010
  component "AN-015\ntwo generated solutions committed\nas benchmark fixtures" as AN015
  component "AN-018\nfour package-version authorities,\nnot one" as AN018
}

package "Quality and style" {
  component "AN-011\nmodule source packaged twice,\noutside any build" as AN011
  component "AN-012\n_deleted/, a stub, four design sources,\nthree working notes" as AN012
  component "AN-013\ncommon.ps1.bak and a file\nnamed 0" as AN013
  component "AN-014\n.claude/settings.local.json\ncommitted" as AN014
}

package "Short of the owner's brief" {
  component "AN-019\nthe brief states no goal,\nscope or go-live criterion" as AN019
}

note right of AN001
  The page opens with "You must have an ABP
  Team or a higher license". The module is
  declared licensed — what is unusual is that
  its 50 descriptor schemas ship in this
  repository, at a version behind the line.
end note

note bottom of AN006
  Highest blast radius in the reading: this
  module issues every token in a generated
  application, and the cache is where the
  defects keep landing.
end note

@enduml
```

| ID | Anomaly | Kind | Evidence | Likelihood | Impact |
|---|---|---|---|---|---|
| AN-001 | Fifty JSON schemas and a public manifest for the low-code metadata model ship at the repository root, describing a licensed module whose runtime is not in this delivery — and the manifest is a version behind the line the code is on. `docs/en/low-code/index.md` opens "You must have an ABP Team or a higher license to use this module", so the runtime's absence is declared; what is not declared is that `schemas/low-code/manifest.json` publishes `"version": "10.8"` with a `publicBaseUrl` under `rel-10.8`, while `global.json` pins SDK `11.0.100` and `common.props` carries `11.1.0-preview`. The schemas are a published contract at a version no longer current | Missing from the delivery | `schemas/low-code/manifest.json` (`"version": "10.8"`, `publicBaseUrl .../rel-10.8`); `schemas/low-code/definitions/` (50 files); `docs/en/low-code/index.md` (licence line, runtime services named; 42 files in the folder); `global.json` (`11.0.100`); `common.props` (`11.1.0-preview`); `framework/src/` and `modules/` (no low-code package or folder) | likely | moderate |
| AN-002 | `docs/en/studio/` (178 files) documents ABP Studio — a cross-platform desktop application — and nothing in its index page says the tool is not in this repository. The page reads "ABP Studio is a cross-platform desktop application for ABP and .NET developers" and moves straight to installation; there is no licence line, no source pointer and no statement of absence, and no Studio source exists anywhere in the tree. By contrast `docs/en/suite/index.md` does declare its terms ("You must have an ABP Team or a higher license to use the ABP Suite"), so the delivery already has the convention Studio's page does not follow. A reader learns that Studio exists and how to install it, but cannot learn from the page that its code is elsewhere | Missing from the delivery | `docs/en/studio/index.md` (831 bytes: description, installation pointer, no licence or source statement); `docs/en/studio/` (178 files); `docs/en/suite/index.md` (the licence line Studio's page lacks); repository tree (no Studio source) | likely | moderate |
| AN-003 | `SECURITY.md` states a supported-version table of `7.x.x` supported and `< 7.0.0` unsupported, while the delivery ships `11.0.1` and the code in the tree is `11.1.0-preview`. A vulnerability reporter reads that table and concludes the current release is out of support | Document contradicted by the code | `SECURITY.md` (supported-version table); `latest-versions.json` (`11.0.1`); `common.props` (`Version 11.1.0-preview`) | likely | high |
| AN-004 | `docs/en/release-info/index.md` publishes the versioning and support policy — a two-year lifecycle, Active then LTS — but its release-schedule table still lists only `^10.0.0 Active` and `^9.0.0 LTS`, while 11.0 shipped on 2026-11-19 and the release notes record it. The policy document cannot be used to answer "is 11.0 in support" | Document contradicted by the code | `docs/en/release-info/index.md` (release-schedule table); `docs/en/release-info/release-notes.md` (11.0, 2026-11-19); `latest-versions.json` (`11.0.1`) | likely | moderate |
| AN-005 | Two authorisation servers are shipped and built side by side: the OpenIddict module (`OpenIddict.* 7.10.0`) and the IdentityServer module pinned to `IdentityServer4 4.1.2` and `IdentityServer4.AspNetIdentity 4.1.2` — a library its own vendor discontinued in favour of Duende. The migration guide `identityserver-to-openiddict.md` documents the path away from it, yet the module is still a first-class build target with its own EF Core and MongoDB stores, a `TokenCleanupBackgroundWorker` and a permission provider | Exceptional entity | `modules/identityserver/` (236 files); `Directory.Packages.props` (`IdentityServer4 4.1.2`); `docs/en/release-info/migration-guides/identityserver-to-openiddict.md`; `modules/openiddict/` | possible | high |
| AN-006 | The OpenIddict module's entity cache is where defects keep landing. Eight commits in nine days change how tokens and authorisations are cached against the database: no cache reads inside a transaction (`e87fd88`), no write on `FindAsync` (`8af28e8`), removal on revoke and delete (`036cfe9`, `b3bcc8f`, `0d3c013`), a concurrency-stamp check in the token and authorization stores (`d1f0575`), a disposed-context guard in the concurrency handler (`1be9e9c`), and a transactional Mongo bulk revoke (`47fba8e`). Each fix corrects the previous one's model of when the cache may be trusted, and the module has since taken two further changes on the same surface (`5df6a6a` on logout-callback lookup, `b6457cc` binding wildcard redirect URIs to the registered callbacks and the user's tenant) | Unstable area | `036cfe9`; `8af28e8`; `e87fd88`; `b3bcc8f`; `0d3c013`; `d1f0575`; `1be9e9c`; `47fba8e` (all 2026-11-27 to 2026-11-30); `5df6a6a`; `b6457cc`; `modules/openiddict/src/Volo.Abp.OpenIddict.Domain/Volo/Abp/OpenIddict/AbpOpenIddictCacheBase.cs` | likely | high |
| AN-007 | One dependency is pinned to a preview build in a package that ships: `MySql.EntityFrameworkCore 11.0.0-preview`, with the file's own comment that the 10.x line fails on EF Core 11 and that the pin moves once EF Core 11 ships — while every other dependency in the same file is on a released version and EF Core itself is already `11.0.0`. The MySQL provider path therefore rests on a preview package | Exceptional entity | `Directory.Packages.props` (`MySql.EntityFrameworkCore 11.0.0-preview`, with the comment above it); `framework/src/Volo.Abp.EntityFrameworkCore.MySQL/` | likely | moderate |
| AN-008 | The microservice template family that the documentation and the CLI both offer is absent from `templates/`. `templates/` holds six families — `app/`, `app-nolayers/`, `module/`, `console/`, `maui/`, `wpf/` — while `docs/en/get-started/microservice.md` and `docs/en/solution-templates/microservice/` (129 files) describe a seventh, and the CLI builds it from its own embedded templates under `ProjectBuilding/Templates/Microservice/` (five classes including `MicroserviceProTemplate`, `MicroserviceServiceTemplateBase` and `UpdateDockerImagesStep`). Anyone editing `templates/` expecting to change the microservice template will not find it | Missing from the delivery | `templates/` (six family folders: `app/`, `app-nolayers/`, `module/`, `console/`, `maui/`, `wpf/`); `docs/en/get-started/microservice.md`; `docs/en/solution-templates/microservice/`; `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/ProjectBuilding/Templates/Microservice/` | likely | moderate |
| AN-009 | The Angular workspace runs two test runners at once. `npm/ng-packs/package.json` carries Jest `~30.4.2` with `jest-preset-angular` and Vitest `^4.0.0`, and the workspace configures both at its root — `jest.config.ts`, `jest.preset.js` and `vitest.config.mts`. Of the 15 packages under `npm/ng-packs/packages/`, 13 carry **both** a `jest.config.ts` and a `vitest.config.mts`, `cms-kit` carries Jest only, `core` carries Vitest only. A contributor has to know which harness a package is on before writing a test, and `test:vitest` sits beside `test` in the root scripts | Unstable area | `npm/ng-packs/package.json` (both runners in `devDependencies`, and `test:vitest` beside `test`); `npm/ng-packs/jest.config.ts`; `npm/ng-packs/jest.preset.js`; `npm/ng-packs/vitest.config.mts`; `npm/ng-packs/packages/cms-kit/jest.config.ts`; `npm/ng-packs/packages/core/vitest.config.mts`; `npm/ng-packs/packages/theme-shared/` (both files); `npm/ng-packs/tools/ai-migrations/MIGRATE_VITEST_4.md` | likely | moderate |
| AN-010 | Five Blazor theming packages each vendor the same flag-icon set and the same FontAwesome webfonts: 1,349 files under `wwwroot/` across `Volo.Abp.AspNetCore.Components.MauiBlazor.Theming` (271), `.MauiBlazor.Theming.MudBlazor` (269), `.Server.Theming.MudBlazor` (269), `.WebAssembly.Theming` (271) and `.WebAssembly.Theming.MudBlazor` (269). Each copy is 258 flag SVGs, 2 flag CSS files and 9 FontAwesome files; two of the five also carry a bootstrap build. Any flag set or font upgrade has to be applied five times | Exceptional entity | `framework/src/Volo.Abp.AspNetCore.Components.MauiBlazor.Theming/wwwroot/libs/` (271 files); `framework/src/Volo.Abp.AspNetCore.Components.MauiBlazor.Theming.MudBlazor/wwwroot/libs/` (269); `framework/src/Volo.Abp.AspNetCore.Components.Server.Theming.MudBlazor/wwwroot/libs/` (269); `framework/src/Volo.Abp.AspNetCore.Components.WebAssembly.Theming/wwwroot/libs/` (271); `framework/src/Volo.Abp.AspNetCore.Components.WebAssembly.Theming.MudBlazor/wwwroot/libs/` (269) | likely | low |
| AN-011 | Three directories hold pre-packaged copies of module source rather than source the build reads: `source-code/` and `studio/source-codes/` each carry the same 18 `.csproj` plus 18 `.zip`, and `templates/` generates its own solutions from the CLI. The two source trees are the same set, so the repository stores each module's packaged source twice, outside any build, and nothing in the tree regenerates or verifies them | Inferior quality | `source-code/` (37 files: `SourceCodes.slnx` plus 18 pairs); `studio/source-codes/` (36 files: the same 18 pairs, no solution file); `nupkg/pack.ps1` | likely | low |
| AN-012 | Editorial residue is published alongside the documentation: `docs/en/_deleted/` holds 14 retired getting-started pages, `docs/en/basic.md` is a one-line redirect stub, `docs/en/_resources/` holds four design source files (`Diagrams.docx`, `Diagrams.pptx`, two `.psd`), and `docs/en/studio/` carries three working notes rather than documentation — `_notes.md` (a screenshot re-take list), `_planning.md` (an open checklist) and `_notes-quick-start-microservice.md` — all sitting in the tree the site publishes from | Inferior quality | `docs/en/_deleted/` (14 files); `docs/en/basic.md`; `docs/en/_resources/` (4 files); `docs/en/studio/_notes.md`; `docs/en/studio/_planning.md`; `docs/en/studio/_notes-quick-start-microservice.md` | likely | low |
| AN-013 | Two files in the release tooling's folder are leftovers rather than scripts: `nupkg/common.ps1.bak` (a backup of the shared script beside the script) and `nupkg/0` (a file whose name is a single character, holding no declared purpose). Neither is invoked by any script the tree names | Suspicious coding style | `nupkg/` (7 files, including `common.ps1.bak` and `0`); `nupkg/pack.ps1`; `nupkg/common.ps1` | likely | low |
| AN-014 | The repository commits a machine-local settings file: `.claude/settings.local.json` sits beside the shared `.claude/skills/` tree of 18 skill files. Every other configuration file here is either tracked deliberately or ignored; this one is named the way tools name the file a developer is expected to keep private | Suspicious coding style | `.claude/settings.local.json`; `.claude/skills/` (18 files); `.gitignore` | possible | low |
| AN-015 | Two full generated ABP solutions are committed as benchmark fixtures: `test/AbpNet10vsNet11PerfTest/abp10/` and `abp11/`, 177 files each, containing complete `src/` trees, migrations, `wwwroot` asset sets and their own `.cursor/rules`. With the k6 scenarios, the scripts and a 16-file report folder that includes a `.pptx` and eight chart images, the harness is 383 files — the second-largest single area in the delivery, larger than any module except CMS Kit | Exceptional entity | `test/AbpNet10vsNet11PerfTest/` (383 files); `test/AbpNet10vsNet11PerfTest/abp10/src/`; `test/AbpNet10vsNet11PerfTest/abp11/src/`; `test/AbpNet10vsNet11PerfTest/report/` (16 files) | likely | low |
| AN-016 | `docs/en/modules/index.md` — the delivery's own list of its application modules — is wrong in six ways against the tree. Five modules that ship under `modules/` are not on it: `basic-theme`, `blogging`, `blob-storing-database`, `client-simulation` and `users`. One module that is on it, **Operation Rate Limiting**, has neither a folder under `modules/` nor a package directory under `framework/src/` named for it. A reader of the index cannot learn that five of the eighteen delivered modules exist, and is told one exists that does not | Document contradicted by the code | `docs/en/modules/index.md` (the full module list); `modules/` (18 folders, five of them unlisted); `modules/client-simulation/` (60 files, `NuGet.md`, `.abpmdl`, `.abpsln`); `modules/basic-theme/` (305 files); `modules/blogging/` (421 files); `modules/blob-storing-database/` (120 files); `modules/users/` (52 files); `docs/en/modules/operation-rate-limiting.md`; `framework/src/` (no rate-limiting package) | likely | moderate |
| AN-017 | An executable sits at the repository root with no source anywhere in the tree: `smtp-prober-email-sender.exe`. Every other committed binary here is either accompanied by its source (`tools/github-changelog-generator/generator.exe` beside its Go module, `tools/localization-key-synchronizer/LocalizationKeySynchronizer.exe` beside its C# project) or is a third-party tool with its origin named (`tools/nuget/nuget.exe`, `deploy/plink.exe`). This one is at the root, is named for a purpose the delivery does not otherwise contain, and nothing in the tree builds, invokes or documents it | Missing from the delivery | `smtp-prober-email-sender.exe` (repository root); `tools/github-changelog-generator/generator.exe`; `tools/localization-key-synchronizer/LocalizationKeySynchronizer.exe`; `tools/nuget/nuget.exe`; `deploy/plink.exe` | likely | low |
| AN-018 | Package versions are pinned in four places rather than one, and the pins are not derived from each other: the root `Directory.Packages.props`, `templates/Directory.Packages.props` (which pins what every generated solution will resolve), `modules/virtual-file-explorer/app/Directory.Packages.props` (a module opting out of the root file) and `test/AbpNet10vsNet11PerfTest/Directory.Packages.props`, with `latest-versions.json` and `common.props` carrying release numbers beside them. Central package management was adopted to have one place for these, and the delivery has four | Exceptional entity | `Directory.Packages.props`; `templates/Directory.Packages.props`; `modules/virtual-file-explorer/app/Directory.Packages.props`; `test/AbpNet10vsNet11PerfTest/Directory.Packages.props`; `common.props`; `latest-versions.json` | likely | moderate |
| AN-019 | The owner's brief states nothing the delivery can be measured against. `.iari/README.md` is 47 bytes: who maintains the delivery and which subsystem he maintains. It names no goal, no scope, no go-live criterion and no exclusion, so no part of this delivery can be shown to satisfy it or to fall short of it, and nothing in it ranks one area above another. Every consequence downstream is the Project Manager's: the reading order in Priorities is chosen from code weight and the commit record, not from what the owner said matters, and the Risk List inherits a project with no stated success condition | Short of the owner's brief | `.iari/README.md` (47 bytes, sha `5fda896`); Priorities (its opening paragraph records the same fact as the reason for the order) | likely | moderate |

## Priorities
Order is set by two things and nothing else: where the commit record shows the work going, and where the code concentrates. The owner's brief does not rank anything — AN-019 records that it names the maintainer and "the ABP core framework" and stops — so in its place I use the weight of the code and the two weeks of history read in this iteration. Both point at the same places.

The reading order below is for Excavation. It is not a judgement about what matters to the owner; it is where a reader who has one pass to spend should spend it.

```plantuml
@startuml
title Reading order for the next phase, and what put each area where it is

skinparam componentStyle rectangle
skinparam packageStyle rectangle

package "First: the base everything else compiles against" {
  component "1 — Volo.Abp.Core + Modularity\nAbpModule lifecycle, ModuleLoader,\nDI, type and assembly finding" as P1
  component "2 — the convention engine\nAbpServiceConvention, AbpDbContext,\nUnitOfWork, repository registration" as P2
}

package "Second: where the defects actually land" {
  component "3 — OpenIddict module\neight cache-coherence commits in nine days" as P3
  component "4 — cross-cutting semantics\nauthorization, auditing, filters on\ninherited and derived types" as P4
  component "5 — CMS Kit and Blogging\nnine consecutive security fixes" as P5
}

package "Third: the surfaces a consumer meets first" {
  component "6 — CLI\nthe one entry point with real bodies read" as P6
  component "7 — HTTP and API surface\napi-definition, proxies, dynamic clients" as P7
  component "8 — templates and the Angular workspace\nhow a solution is actually born" as P8
}

package "Fourth: read once, record, and leave" {
  component "9 — provider integrations\none pattern repeated 30 times" as P9
  component "10 — docs/, test/, tools/, source-code/\nevidence and fixtures, not product" as P10
}

P1 --> P2 : compiles into
P2 --> P3 : the stores and the cache sit on
P2 --> P4
P3 --> P5 : the same review found both
P6 --> P7
P8 --> P7 : generated clients read

note bottom of P3
  An area that needs eight corrective
  commits on one theme in nine days is
  not read once and understood.
end note

@enduml
```

| Order | Area | Why it comes first | Anchor |
|---|---|---|---|
| 1 | `framework/src/Volo.Abp.Core/` — the module system, DI, reflection | Everything in the delivery compiles against it and nothing in it can be understood in isolation from what depends on it. `AbpModule` defines the six lifecycle hooks every module overrides; `ModuleLoader` and `ModuleManager` decide what loads and when; the conventional registration in `DependencyInjection/` (43 files) decides what every other package's services resolve to. Read first because every later reading assumes its vocabulary | `framework/src/Volo.Abp.Core/Volo/Abp/Modularity/AbpModule.cs`; `framework/src/Volo.Abp.Core/Volo/Abp/Modularity/ModuleLoader.cs`; `framework/src/Volo.Abp.Core/Volo/Abp/Modularity/ModuleManager.cs`; `framework/src/Volo.Abp.Core/Volo/Abp/DependencyInjection/` (43 files) |
| 2 | The convention engine — `AbpServiceConvention`, `AbpDbContext`, `UnitOfWork`, repository registration | These three are how ABP turns ordinary classes into an application: `AbpServiceConvention` derives every HTTP route from a class name and a method name, `AbpDbContext` supplies the filters and conventions every module's schema inherits, and `UnitOfWork` decides every transaction boundary in the system. A reading that skips them will misread every module it opens afterwards | `framework/src/Volo.Abp.AspNetCore.Mvc/Volo/Abp/AspNetCore/Mvc/Conventions/AbpServiceConvention.cs`; `framework/src/Volo.Abp.EntityFrameworkCore/Volo/Abp/EntityFrameworkCore/AbpDbContext.cs`; `framework/src/Volo.Abp.Uow/Volo/Abp/Uow/UnitOfWork.cs`; `framework/src/Volo.Abp.Ddd.Domain/Volo/Abp/Domain/Repositories/RepositoryRegistrarBase.cs` |
| 3 | `modules/openiddict/` | The most concentrated instability in the reading: eight commits on one theme in nine days, all of them about when the entity cache may be trusted against the database (AN-006), with two further changes since on redirect binding and logout-callback lookup. It is also where a wrong answer is most expensive — this module issues every token in a generated application | `modules/openiddict/src/Volo.Abp.OpenIddict.Domain/Volo/Abp/OpenIddict/AbpOpenIddictCacheBase.cs`; `modules/openiddict/src/Volo.Abp.OpenIddict.Domain/Volo/Abp/OpenIddict/Tokens/AbpOpenIddictTokenStore.cs`; commits `036cfe9`, `8af28e8`, `e87fd88`, `b3bcc8f`, `0d3c013`, `d1f0575`, `1be9e9c`, `47fba8e`, `5df6a6a`, `b6457cc` |
| 4 | Cross-cutting semantics — authorization, auditing, data filters, applied to inheritance | The release-hardening window spent more commits here than anywhere else: class-level authorization and features on inherited service methods (twice), audit attributes on inherited methods (twice), tenant and soft-delete filters on derived entities. These are the rules that silently decide who may call what and what gets recorded, and the history says their treatment of inheritance is not settled | commits `543614a`, `f4d0d77`, `03c4e09`, `e6b7c4d`, `bd8b11f`, `2e23fc4`; `framework/src/Volo.Abp.Authorization/`; `framework/src/Volo.Abp.Auditing/`; `framework/src/Volo.Abp.EntityFrameworkCore/Volo/Abp/EntityFrameworkCore/GlobalFilters/`; `framework/src/Volo.Abp.EntityFrameworkCore/Volo/Abp/EntityFrameworkCore/AbpDbContext.cs` |
| 5 | `modules/cms-kit/`, `modules/blogging/` | Nine consecutive CMS Kit fixes and two Blogging ones, all in the same security review: sorting allow-lists bypassed, comment tooltips unencoded, regex backtracking in content widgets, caches not invalidated, unauthorized menu items exposed, unpublished posts visible, blog HTML rendered unsanitized. CMS Kit is also the largest module in the delivery at 949 files, and Blogging the second at 421 — and Blogging is one of the five modules the delivery's own index does not list (AN-016) | `modules/cms-kit/src/`; `modules/blogging/src/`; commits `0c3cbe4`, `9792cf8`, `5edfbab`, `5092e24`, `d29f6bb`, `e8aef94`, `1248c22`, `404aeae`, `0948902`, `55fcab1`, `f319a0c` |
| 6 | `framework/src/Volo.Abp.Cli/` and `Volo.Abp.Cli.Core/` | The only entry point whose bodies were read in this iteration, and the delivery's actual front door: a developer's first contact with ABP is `abp new`. Its command set (54 files under `Commands/`), its template pipeline (126 files under `ProjectBuilding/`) and its MCP mode are what turn the framework into a solution. It also carries a security surface of its own — the hardening commits touch CLI token files, package resource mappings and generated proxy code — and it is where the microservice templates live that `templates/` does not hold (AN-008) | `framework/src/Volo.Abp.Cli/Volo/Abp/Cli/Program.cs`; `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/CliService.cs`; `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/ProjectBuilding/` (126 files); `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/Commands/` (54 files) |
| 7 | The HTTP and API surface — `Volo.Abp.Http`, `Volo.Abp.Http.Client`, `Volo.Abp.AspNetCore.Mvc` | Every client in every generated solution talks through it: the api-definition model that feeds proxy generation, the dynamic proxy interceptor, the static client proxies, the conventional routing. A defect here changes the wire contract of every application, which is why the migration guides document its changes version by version | `framework/src/Volo.Abp.Http/Volo/Abp/Http/Modeling/`; `framework/src/Volo.Abp.Http.Client/Volo/Abp/Http/Client/DynamicProxying/DynamicHttpProxyInterceptor.cs`; `framework/src/Volo.Abp.AspNetCore.Mvc/` (121 files); `docs/en/release-info/migration-guides/abp-11-0.md` |
| 8 | `templates/` and `npm/ng-packs/` | How a solution is born, and how its Angular half is built. Read after the convention engine and the API surface, because a template is mostly a composition of both. Both need reading for a reason of their own: `templates/Directory.Packages.props` is one of the four places a package version is pinned (AN-018), and the Angular workspace is mid-migration between two test runners (AN-009) | `templates/app/aspnet-core/src/`; `templates/module/`; `templates/Directory.Packages.props`; `npm/ng-packs/packages/` (1,445 files); `npm/ng-packs/package.json`; commits `efb5579`, `6d81960`, `677eb6d` |
| 9 | The provider integrations under `framework/src` | Around thirty packages, each one an adapter to a technology: EF Core's six database providers, MongoDB, Dapper, MemoryDb, Redis, RabbitMQ, Kafka, Azure Service Bus, Rebus, Dapr, six blob stores, three schedulers, MailKit, LDAP. They follow one repeated pattern, so after two or three the rest are read by difference. They come after the base because their job is to satisfy interfaces the base defines — and one of them rests on a preview package (AN-007) | `framework/src/Volo.Abp.EntityFrameworkCore.SqlServer/`; `framework/src/Volo.Abp.MongoDB/`; `framework/src/Volo.Abp.BlobStoring.*/`; `framework/src/Volo.Abp.EventBus.*/`; `framework/src/Volo.Abp.BackgroundJobs.*/` |
| 10 | `docs/`, `test/`, `tools/`, `source-code/`, `ai-rules/` | Evidence about the system rather than the system: the documentation site is read where a page describes code that is present, and recorded as contradicted where it does not (AN-002, AN-004, AN-016); the benchmark harnesses and the packaged source copies are fixtures (AN-011, AN-015); the two auxiliary tools are 31 files of Go and C#, and the root carries an executable with no source at all (AN-017). Read once for what they say, then left | `docs/en/` (5,433 files); `test/` (674 files); `tools/` (31 files); `source-code/` (37 files); `studio/` (36 files); `ai-rules/` (19 files) |

The order is deliberately not by size. `modules/cms-kit` is the largest module and comes fifth; `framework/src/Volo.Abp.Core` is 313 files and comes first, because everything else is written in its terms. And four areas sit outside the ten, each for a reason that is recorded rather than left implicit: `modules/identityserver` (236 files) is a superseded authorisation server kept for compatibility and is read for what it still serves, not for what it does (AN-005); `schemas/low-code` (51 files) is read last of all, because it is the descriptor contract of a licensed module the delivery does not contain (AN-001); `docs/en/studio/` and `docs/en/suite/` describe two tools that are not here at all (AN-002); and the five `Volo.Abp.AspNetCore.Components.*Theming` packages are not read as theming code, because 1,349 of their files are five copies of the same flag and font assets (AN-010).

## Coverage
**Measurement tools unavailable this iteration.** Four of the reading tools failed on every call, across both stages of this iteration, and were not retried after the platform reported them as unexplained failures: `scm_get_code_outline` (the per-area definition and line count), `scm_find_code_names` (who calls a given type), `scm_anchor_element` (registering an `EP-NNN` or an `AN-NNN` against the paths that carry it) and `scm_get_unanchored_code` (which files no recovered element is anchored to). The consequences are recorded rather than worked around:

- the size figures come from `scm_get_repo_tree` and the manifest files, not from a measured definition count;
- no `EP-NNN` and no `AN-NNN` is registered in the trace graph, so the only anchor for either is the path and lines written in the Perimeter and Anomalies tables;
- this table cannot say which files no element covers, so "unread" below means *not opened by me*, and never *covered by no element*.

The next iteration repeats these four calls before it reads anything else. Everything else this iteration needed — the repository tree, the commit lists, and file bodies — was read successfully.

Read means the file was opened and its body is the basis of what the artifact says. Sampled means the folder's structure, size and naming were read from the tree, and a few of its files were opened, but most of its content was not. Unread means nothing in it was opened.

| Area | Files | Read | Unread and why |
|---|---|---|---|
| `.iari/` | 1 | Read — `README.md` in full (47 bytes) | — |
| Root manifests — `global.json`, `common.props`, `Directory.Build.props`, `Directory.Build.targets`, `Directory.Packages.props`, `latest-versions.json`, `NuGet.Config`, `configureawait.props`, `common.test.props` | 9 | Read — `global.json`, `common.props`, `Directory.Build.props`, `Directory.Packages.props`, `latest-versions.json` in full; `Directory.Build.targets`, `NuGet.Config`, `configureawait.props`, `common.test.props` listed only | The four listed only: their content is MSBuild plumbing the five read files already establish (one is an import target, one a feed list, one a Fody weaver setup) |
| Root files outside the manifests — `smtp-prober-email-sender.exe`, `.cursorrules`, `.dockerignore`, `.gitattributes`, `codecov.yml`, `common.DotSettings`, `delete-bin-obj.ps1` | 7 | Sampled — the tree lists each; `smtp-prober-email-sender.exe` is recorded in AN-017 on the strength of its name, its position and the absence of any source or reference to it in the tree | The bodies: a binary with no source cannot be read, and the six configuration files are plumbing the read manifests already establish |
| `framework/src` | 5,993 | Sampled — the tree, every package directory and file name, and the bodies of `Volo.Abp.Core/Volo/Abp/Modularity/AbpModule.cs`, `Volo.Abp.Cli/Volo/Abp/Cli/Program.cs`, `Volo.Abp.Cli.Core/Volo/Abp/Cli/CliService.cs`, `Commands/CliCommand.cs`, `Commands/CommandSelector.cs`, `CliUrls.cs`, `Volo.Abp.AspNetCore.Mvc/Volo/Abp/AspNetCore/Mvc/Conventions/AbpServiceConvention.cs`, `ApiExploring/AbpApiDefinitionController.cs`, `Volo.Abp.AspNetCore.SignalR/Volo/Abp/AspNetCore/SignalR/AbpHub.cs`, `Volo.Abp.BackgroundJobs/Volo/Abp/BackgroundJobs/BackgroundJobWorker.cs`, `Volo.Abp.Core/Volo.Abp.Core.csproj` | ~130 package directories were not opened beyond their file listing: breadth over depth for this iteration. The five clusters named in Priorities are where Excavation reads first. The five Blazor theming packages were left closed on purpose — 1,349 of their files are the same vendored `flag-icon` set and FontAwesome webfonts, recorded in AN-010 |
| `framework/test` | 1,767 | Sampled — the tree and the per-project folder names only; no test body was opened | Every test body. What the tests assert is Excavation's to read; this iteration records only that every `framework/src` package has a matching `.Tests` project, which the folder names show |
| `modules/` | 5,305 | Sampled — the tree, all 18 module folders with their `src/`, `test/`, `host/` and `app/` subtrees, and the bodies of `identity/.../IdentityDbContext.cs`, `account/.../AccountController.cs`, `openiddict/.../TokenController.cs`, `openiddict/.../TokenCleanupBackgroundWorker.cs`, `docs/.../GithubDocumentSource.cs` | The other 13 modules' code. Their schemas were read from the `DbContext` and repository class names the tree exposes, not from the bodies; `cms-kit` (949 files) and `blogging` (421 files) are the two largest and were not opened at all |
| `npm/ng-packs` | 1,544 | Sampled — the tree, `package.json` in full, `apps/dev-app/src/app/app.routes.ts` in full, the `packages/*/` layout of all 15 packages, and the test-runner configuration each package carries (the basis of AN-009) | The 15 packages' component bodies. Only the account, identity, tenant-management and setting-management route and component files are named in the Perimeter; `core` (294 files) and `theme-shared` (163 files) are the two largest and were not opened |
| `npm/packs` | 192 | Sampled — the tree and the `abp.resourcemapping.js` convention every pack shares | The packs' individual `package.json` version pins |
| `templates/` | 1,463 | Sampled — the tree of all six family folders, and the file names inside the layered `app/aspnet-core/src` (the DbMigrator, the `EntityFrameworkCore` context and its `20260220031648_Initial` migration); `templates/Directory.Packages.props` read as a version authority (AN-018) | No `.csproj`, `Program.cs` or `.razor` body in any template. The microservice family is not in this folder at all — it is generated from templates embedded in `framework/src/Volo.Abp.Cli.Core/Volo/Abp/Cli/ProjectBuilding/Templates/Microservice/`, which were listed but not opened (AN-008). What each template's generated application does is Excavation's to read |
| `schemas/low-code` | 51 | Sampled — `manifest.json` and the 50 schema file names | The 50 schema bodies. The version mismatch they carry (`10.8` against `11.0.100`) is read from the manifest, not from a schema |
| `docs/` | 5,437 | Read — recorded in full in Documentation this session, from the tree and the pages' own content: every top-level folder, its file count, and the currency of each document cluster against the code it describes. Six pages were opened in full for the anomaly rows: `docs/en/modules/index.md`, `docs/en/modules/audit-logging.md`, `docs/en/modules/audit-logging-pro.md`, `docs/en/low-code/index.md`, `docs/en/studio/index.md`, `docs/en/suite/index.md` | The 2,074 `Community-Articles/` files and the 678 `Blog-Posts/` files, opened only for their dates and topics — they are third-party and historical evidence. The remaining 195 files under `docs/en/studio/` and `docs/en/suite/` were not opened; AN-002 rests on the two index pages alone |
| `build/`, `deploy/`, `nupkg/` | 23 | Sampled — the tree and the script names | Every script body. The Perimeter names `build-all.ps1` and `test-all.ps1` as the scripts CI invokes, read from `.github/workflows/`, not from the scripts themselves. The two leftover files in `nupkg/` are recorded in AN-013 from the tree alone |
| `.github/` | 33 | Sampled — the tree, the 13 workflow file names and the 7 issue-template names | Every workflow body. That `build-and-test.yml` exists and is the badge target is read from `README.md`, not from the workflow |
| `test/` | 674 | Sampled — the tree of both benchmark harnesses, the file names of their solutions, k6 scenarios and report files, and `test/AbpNet10vsNet11PerfTest/Directory.Packages.props` as a version authority (AN-018) | The harness bodies. The 383 files of `AbpNet10vsNet11PerfTest/` are two generated ABP solutions; their content is generated, not authored here |
| `tools/` | 31 | Sampled — the tree, the `go.mod` and `.csproj` file names, and the two prebuilt executables beside their sources | The Go and C# sources behind the two tools |
| `ai-rules/`, `.agents/`, `.claude/` | 56 | Sampled — the tree and the 19 `.mdc` rule names plus their 18 plus 19 `SKILL.md` mirrors; `.claude/settings.local.json` recorded in AN-014 from the tree | The rule bodies. `docs/CONTRIBUTING.md` establishes them as evidence of how solutions are written; what each rule says was not opened |
| `source-code/`, `studio/` | 73 | Sampled — the tree: 18 `.csproj` and 18 `.zip` in each of two identical trees | The `.zip` contents. Both trees are pre-packaged copies of module source, and the same modules are delivered as live source in `modules/` |
| `apiSpec/` | 1 | Sampled — the file name | The file body |
| `docs/artifacts/` — this process's own artifacts | 2 | Read — `discovery/system-inventory.md` and `environment/development-case.md` are this process's output, not the existing system | — |

## Traceability
Every element below was recovered from the code, not derived from a declared requirement: the `EP-NNN` rows come from the entry points the repository exposes, the `AN-NNN` rows from what the tree and the commit record show. Their `Traces From` is therefore empty, and the anchor written beside each in Perimeter and Anomalies is its source.

Two anomalies sit on an entry point and carry a `DependsOn` edge to it. AN-006 is a defect in how the OpenIddict token cache behaves, and it is observable at `EP-011` — the token endpoint — and at `EP-014`, the cleanup worker that reads and deletes the same cache. AN-008 is a template family the documentation offers and `templates/` lacks; it is reachable only through `EP-004`, the CLI command that generates a microservice solution from its own embedded templates. The other seventeen anomalies sit on code that no entry point of this delivery passes through — a schema whose module is licensed and absent (AN-001), documents for two tools that are not here (AN-002, AN-004, AN-016), a duplicated asset set (AN-010), a superseded module (AN-005), a binary with no source (AN-017), a version authority split four ways (AN-018), the owner's brief itself (AN-019) — so they carry no edge, and their anchor is their evidence.

| Element | Traces From | Link Type | Traces To |
|---|---|---|---|
| EP-001 | — | — | — |
| EP-002 | — | — | — |
| EP-003 | — | — | — |
| EP-004 | — | — | — |
| EP-005 | — | — | — |
| EP-006 | — | — | — |
| EP-007 | — | — | — |
| EP-008 | — | — | — |
| EP-009 | — | — | — |
| EP-010 | — | — | — |
| EP-011 | — | — | — |
| EP-012 | — | — | — |
| EP-013 | — | — | — |
| EP-014 | — | — | — |
| EP-015 | — | — | — |
| EP-016 | — | — | — |
| EP-017 | — | — | — |
| EP-018 | — | — | — |
| EP-019 | — | — | — |
| EP-020 | — | — | — |
| EP-021 | — | — | — |
| EP-022 | — | — | — |
| EP-023 | — | — | — |
| EP-024 | — | — | — |
| EP-025 | — | — | — |
| EP-026 | — | — | — |
| EP-027 | — | — | — |
| EP-028 | — | — | — |
| EP-029 | — | — | — |
| EP-030 | — | — | — |
| EP-031 | — | — | — |
| EP-032 | — | — | — |
| EP-033 | — | — | — |
| EP-034 | — | — | — |
| EP-035 | — | — | — |
| EP-036 | — | — | — |
| AN-001 | — | — | — |
| AN-002 | — | — | — |
| AN-003 | — | — | — |
| AN-004 | — | — | — |
| AN-005 | — | — | — |
| AN-006 | — | DependsOn | EP-011, EP-014 |
| AN-007 | — | — | — |
| AN-008 | — | DependsOn | EP-004 |
| AN-009 | — | — | — |
| AN-010 | — | — | — |
| AN-011 | — | — | — |
| AN-012 | — | — | — |
| AN-013 | — | — | — |
| AN-014 | — | — | — |
| AN-015 | — | — | — |
| AN-016 | — | — | — |
| AN-017 | — | — | — |
| AN-018 | — | — | — |
| AN-019 | — | — | — |

