## Document Control

Phase: Survey
Status: Draft — Perimeter is written this iteration; Technology and Size, Persistent Data, History, Anomalies, Priorities and Coverage are written by the stages that follow
Milestone Target: end-of-Survey (SBC) — not yet achieved
Owner: Software Archaeologist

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
| Volo.Abp.Core | Layer | The base every other package builds on: the module system (`AbpModule` with its six lifecycle hooks, `ModuleLoader`, `ModuleManager`, `DependsOnAttribute`), conventional dependency injection, type and assembly finding, exceptions, threading, retry, GUIDs, virtual-file primitives | `framework/src/Volo.Abp.Core/` |
| DDD building blocks | Layer | Entities, aggregate roots, value objects, repositories and their registration, domain services, entity change events and their distributed-event mapping, application services with the CRUD and DTO contracts | `framework/src/Volo.Abp.Ddd.Domain/`; `framework/src/Volo.Abp.Ddd.Domain.Shared/`; `framework/src/Volo.Abp.Ddd.Application/`; `framework/src/Volo.Abp.Ddd.Application.Contracts/` |
| Unit of work and data | Layer | The ambient unit of work, its transaction boundary and rollback, database and transaction API binding, connection-string resolution, data filters (soft delete, multi-tenant), data seeding | `framework/src/Volo.Abp.Uow/`; `framework/src/Volo.Abp.Data/` |
| Cross-cutting services | Layer | The framework's reusable concerns, each an independent package: authorization and permissions, auditing, validation, features and global features, settings, multi-tenancy, localisation, timing, caching, blob storing, event bus (local and distributed, inbox and outbox), background jobs and workers, distributed locking, emailing, SMS, text templating, imaging, JSON, object extending and mapping, specifications, serialization, security and claims, Dapr, AI and AgentTools | `framework/src/Volo.Abp.Authorization/`; `framework/src/Volo.Abp.Auditing/`; `framework/src/Volo.Abp.Validation/`; `framework/src/Volo.Abp.Features/`; `framework/src/Volo.Abp.Settings/`; `framework/src/Volo.Abp.MultiTenancy/`; `framework/src/Volo.Abp.Localization/`; `framework/src/Volo.Abp.Caching/`; `framework/src/Volo.Abp.BlobStoring/`; `framework/src/Volo.Abp.EventBus/`; `framework/src/Volo.Abp.BackgroundJobs/`; `framework/src/Volo.Abp.BackgroundWorkers/`; `framework/src/Volo.Abp.DistributedLocking/`; `framework/src/Volo.Abp.Emailing/`; `framework/src/Volo.Abp.TextTemplating/`; `framework/src/Volo.Abp.ObjectExtending/`; `framework/src/Volo.Abp.AI/`; `framework/src/Volo.Abp.AgentTools/` |
| HTTP and API surface | Layer | Hosting and the remote-service surface: the ABP middleware set, conventional controllers (`AbpServiceConvention`), the API definition model and client proxies, dynamic and static C# clients, Swagger, API versioning, SignalR hubs | `framework/src/Volo.Abp.AspNetCore/`; `framework/src/Volo.Abp.AspNetCore.Mvc/`; `framework/src/Volo.Abp.Http/`; `framework/src/Volo.Abp.Http.Client/`; `framework/src/Volo.Abp.AspNetCore.SignalR/`; `framework/src/Volo.Abp.Swashbuckle/` |
| UI kits | Layer | Server-side and client-side UI building blocks: MVC Razor Pages base types and tag helpers, bundling, theming, the Blazorise and MudBlazor component sets, Blazor Server and WebAssembly hosts, and the layout, toolbar and page-alert extension points | `framework/src/Volo.Abp.AspNetCore.Mvc.UI/`; `framework/src/Volo.Abp.AspNetCore.Mvc.UI.Bootstrap/`; `framework/src/Volo.Abp.BlazoriseUI/`; `framework/src/Volo.Abp.MudBlazorUI/`; `framework/src/Volo.Abp.AspNetCore.Components.Web/` |
| Provider integrations | Layer | One package per technology the framework can be pointed at: EF Core and its database providers, MongoDB, Dapper, MemoryDb, Redis caching, RabbitMQ, Kafka, Azure Service Bus, Rebus, Dapr, the blob-store providers, Hangfire, Quartz, TickerQ, MailKit, LDAP, MinIO | `framework/src/Volo.Abp.EntityFrameworkCore/`; `framework/src/Volo.Abp.MongoDB/`; `framework/src/Volo.Abp.Dapper/`; `framework/src/Volo.Abp.Caching.StackExchangeRedis/`; `framework/src/Volo.Abp.EventBus.RabbitMQ/`; `framework/src/Volo.Abp.BlobStoring.Aws/`; `framework/src/Volo.Abp.BackgroundJobs.HangFire/` |
| CLI and tooling | Layer | The `abp` command-line tool: argument parsing, command selection, template-based project generation, module and package installation, proxy generation, localisation translation, build orchestration, an MCP server mode and an agent-tool surface | `framework/src/Volo.Abp.Cli/`; `framework/src/Volo.Abp.Cli.Core/` |
| Account module | Subsystem | Login, logout, password check, profile and dynamic claims over one HTTP API (`/api/account`), with MVC pages and an OpenIddict and an IdentityServer variant | `modules/account/src/` |
| Identity module | Subsystem | Users, roles, claims, organisation units, security logs, link users, delegations, sessions and passkeys, with user and role management in MVC, Blazor and Angular | `modules/identity/src/` |
| OpenIddict module | Subsystem | The OpenID Connect server: the token endpoint with six grant types plus extension grants, authorize, end-session and userinfo controllers, applications, scopes, authorisations and tokens with their cleanup worker | `modules/openiddict/src/` |
| IdentityServer module | Subsystem | The IdentityServer-era authorisation server: clients, API resources and scopes, identity resources, persisted grants, device flow, token cleanup | `modules/identityserver/src/` |
| Administration modules | Subsystem | Permission management, setting management, feature management and tenant management, each with its own domain, EF Core and MongoDB stores, HTTP API and UI | `modules/permission-management/src/`; `modules/setting-management/src/`; `modules/feature-management/src/`; `modules/tenant-management/src/`; `modules/users/src/` |
| Audit logging module | Subsystem | Persists the audit log entries and entity changes the framework produces, over EF Core and MongoDB stores | `modules/audit-logging/src/` |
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
| Application templates | Subsystem | Seven template families — layered app, single-layer app, module, microservice, console, MAUI, WPF — each with an Angular or .NET UI face, and the DbMigrator that applies their migrations | `templates/app/`; `templates/app-nolayers/`; `templates/module/`; `templates/console/`; `templates/maui/`; `templates/wpf/` |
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
| EP-011 | `POST /connect/token` — the OpenID Connect token endpoint, dispatching to password, authorization-code, refresh-token, device-code, client-credentials and token-exchange handlers, then to any registered extension grant | Service operation | Client applications | `modules/openiddict/src/Volo.Abp.OpenIddict.AspNetCore/Volo/Abp/OpenIddict/Controllers/TokenController.cs:10-52` |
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
| EP-032 | The audit-log screens the docs describe — list, detail and entity-change modals — reading what `AuditingStore` writes | Screen | Administrator | `modules/audit-logging/src/Volo.Abp.AuditLogging.Domain/Volo/Abp/AuditLogging/AuditLog.cs`; `docs/en/modules/audit-logging.md` — the domain and stores are in the tree, no Razor page for these screens is under `modules/audit-logging/src/` |
| EP-033 | The basic theme demo applications — one page per tag helper and per Blazor component | Screen | Application developer | `modules/basic-theme/test/Volo.Abp.AspNetCore.Mvc.UI.Bootstrap.Demo/Pages/Components/`; `modules/basic-theme/test/Volo.Abp.AspNetCore.Mvc.UI.Theme.Basic.Demo/Pages/Components/` |
| EP-034 | `github-changelog-generator` — a Go console tool that reads a repository's issues and writes release notes | Service operation | Maintainer, from the command line | `tools/github-changelog-generator/src/GithubChangelogGenerator/main.go` |
| EP-035 | `LocalizationKeySynchronizer` — a console tool that compares localisation JSON files and reports missing keys | Service operation | Maintainer, from the command line | `tools/localization-key-synchronizer/src/Program.cs` |
| EP-036 | The GitHub Actions workflows — build-and-test, angular, publish-release, codeql, labeler, docs-syntax check and the version updaters | Platform event | CI pipeline | `.github/workflows/build-and-test.yml`; `.github/workflows/angular.yml`; `.github/workflows/publish-release.yml`; `.github/workflows/check-docs-syntax.yml` |

Rows EP-004, EP-012, EP-015, EP-032 and EP-036 state the entry point as the code declares it; their bodies were not opened this iteration, so what each does beyond its declared contract is a hypothesis until Excavation reads it. The bodies behind EP-001 to EP-011, EP-013, EP-014 and EP-016 were opened and are recorded from what they run.

## Documentation
The delivery carries 5,436 files under `docs/`, of which 5,433 are the English documentation site in `docs/en/`. Two documents govern how a change reaches it — `.iari/README.md` for the owner's own brief and `docs/CONTRIBUTING.md` for this project's contract — and everything else is evidence about the existing system, read but not edited.

Three facts decide how the rest of the documentation is read. The owner's brief is one sentence of 47 bytes naming the maintainer and the subsystem he maintains; it states no goal, scope, go-live criterion or exclusion. The site documents a product, not a delivery: `docs/en/modules/` describes 18 free modules and 17 Pro modules, while `modules/` holds the 18 free ones, so a page can describe code that is not in this repository. And the site carries its own editorial residue — a `_deleted/` folder of 14 retired pages, a redirect stub, and two files of working notes under `docs/en/studio/`.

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
  component ["Blog-Posts 678, Community-Articles 2074,\n_deleted 14, images 893"] as D_ARCHIVE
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

D_RELEASE -[#red]-> C_FW : versioning index stops at 10.x
D_ROOT -[#red]-> C_FW : SECURITY.md stops at 7.x

note right of D_ARCHIVE
  _deleted/ (14 pages) and basic.md are in the
  tree but describe pages the site no longer serves.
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
| `npm/ng-packs/CONTRIBUTING.md` | The commit-message format for the Angular workspace: header `type(scope): subject`, the ten types, the 100-character limit, `BREAKING CHANGE:`. Its scope list names eight packages — `core`, `theme-shared`, `theme-basic`, `identity`, `tenant-management`, `feature-management`, `permission-management`, `setting-management` — while `npm/ng-packs/packages/` now holds sixteen, among them `account`, `account-core`, `cms-kit`, `components`, `oauth`, `schematics` and `generators`. | Outdated | `npm/ng-packs/CONTRIBUTING.md`; `npm/ng-packs/packages/` |
| `ai-rules/README.md` with `ai-rules/**/*.mdc` (19 files) | The ABP-specific rules copied into a generated solution: `common/` (9 — core, DDD patterns, application layer, authorization, multi-tenancy, infrastructure, dependency rules, development flow, CLI commands), `ui/` (3), `data/` (2), `testing/` (1), `template-specific/` (3), each with the `description`/`globs`/`alwaysApply` frontmatter. Eighteen of the same rule names appear a second and third time as `.agents/skills/*/SKILL.md` and `.claude/skills/*/SKILL.md`. | Current | `ai-rules/`; `.agents/skills/`; `.claude/skills/` |
| `docs/en/index.md` | Landing page of the documentation site: the UI options (React, MVC/Razor Pages, Blazor, Angular, React Native, MAUI), the database providers, the four architectural pillars, the cross-cutting concerns, the three tools, the templates, the modules, the books. | Current | `docs/en/index.md` |
| `docs/en/docs-params.json` and `docs/docs-langs.json` | The parameter sets the documentation site substitutes into a page: `UI` (6 values, now including `BlazorWebApp` and `MAUIBlazor`), `BlazorUI` (Blazorise, MudBlazor, dependent on `UI`), `DB` (EF, Mongo), `Tiered`, `Architecture` (Monolith, Tiered, Microservice); and the single site language, `en`. The `UI` values match the template families delivered under `templates/`. | Current | `docs/en/docs-params.json`; `docs/docs-langs.json`; `templates/app/`, `templates/app-nolayers/`, `templates/module/` |
| `docs/en/framework/` (443 files) | The reference for the framework itself: `architecture/` (36 — DDD, modularity and module extension, multi-tenancy, microservices, best practices), `fundamentals/` (19 — DI, options, configuration, caching, authorization, exception handling, localization, logging, validation), `infrastructure/` (71 — event bus, background jobs and workers, audit logging, BLOB storing, settings, features, distributed locking, text templating, AI), `data/` (13 — EF Core and its providers, MongoDB, Dapper, MemoryDb), `api-development/` (11), `ui/` (291 — Angular 174, MVC 65, Blazor 32, React 10, React Native 6, MAUI 1), `dapr/`, `real-time/signalr.md`. | Current | `docs/en/framework/` |
| `docs/en/modules/index.md` with the other 71 files in `docs/en/modules/` | One page per module, split explicitly into framework modules and application modules, and free versus Pro. It lists the 18 free modules that are in `modules/` and 17 Pro modules that are not; it omits `client-simulation`, which is delivered in `modules/client-simulation/` with its own `NuGet.md`. | Outdated | `docs/en/modules/index.md`; `modules/`; `modules/client-simulation/` |
| `docs/en/modules/database-tables.md` | The only place the per-module table names are written down — `AbpAuditLogs`, `AbpBackgroundJobs`, `Blg*`, `Cms*`, `Docs*`, `AbpFeature*`, `AbpSettings`, `AbpTenants`, `AbpUsers`/`AbpRoles`/`AbpOrganizationUnits`, `IdentityServer*`, `OpenIddict*`, plus the Pro-module tables (`Saas*`, `Pay*`, `Frm*`, `Gdpr*`, `Fm*`, `Chat*`, `AbpLanguages`). Each table carries its purpose and its foreign keys. The free-module sections can be checked against `modules/*/src/**/EntityFrameworkCore/*DbContextModelCreatingExtensions.cs`; the Pro-module sections describe tables whose definitions are not in this delivery. | Current | `docs/en/modules/database-tables.md`; `modules/*/src/` |
| `docs/en/modules/chat.md` | The fullest statement of a real-time surface in the delivery: the hub path `/signalr-hubs/chat`, the `ChatMessageEto` / `ChatDeletedMessageEto` / `ChatDeletedConversationEto` triple with the three SignalR client methods behind them, the `IRealTimeChatMessageSender` pair (`DistributedEventBusRealTimeChatMessageSender`, `SignalRRealTimeChatMessageSender`), the settings `Volo.Chat.Messaging.DeletingMessages` and its two companions with their defaults, and the four tables. The source of `Volo.Chat` is not in `modules/`, so the page cannot be checked against code here. | Current | `docs/en/modules/chat.md`; `modules/` (no `chat` folder) |
| `docs/en/low-code/` (42 files) with `schemas/low-code/` (50 schemas and `manifest.json`) | The metadata model behind the dynamic admin screens: the descriptor set (app, entity, property, relation, enum, page, form, dashboard, permission, endpoint, event handler, background job, background worker), the designer workflow, the runtime services `DynamicEntityAppService`, `DynamicPageAppService`, `DynamicEntityUIAppService`, `DynamicPermissionDefinitionProvider`, `CustomEndpointExecutor`, the `/api/low-code/pages/{pageName}/...` endpoints, and the import and export limits. `manifest.json` declares `"version": "10.8"` and `publicBaseUrl .../rel-10.8/schemas/low-code`, while `global.json` pins SDK `11.0.100` and `latest-versions.json` tops out at `11.0.1`; no low-code package exists under `framework/src/` and no low-code folder under `modules/`. | Contradicted by the code | `docs/en/low-code/index.md`; `schemas/low-code/manifest.json`; `global.json`; `latest-versions.json`; `framework/src/`; `modules/` |
| `docs/en/studio/` (178 files) | ABP Studio — a cross-platform desktop tool that is not delivered in this repository: installation, concepts, solution explorer, solution runner, Kubernetes profiles, application monitoring, AI agent, AI testing, custom commands, version mapping. Two of its files are working notes rather than documentation: `_notes.md` (a numbered list of screenshots to re-take) and `_planning.md` (a checklist with tutorials and solution-template sections still open). | Outdated | `docs/en/studio/`; `docs/en/studio/_notes.md`; `docs/en/studio/_planning.md` |
| `docs/en/release-info/release-notes.md` | The only changelog kept in the repository: 33 releases from 2.7 to 11.0 (2026-11-19), major features only, each release naming what it upgraded (.NET, Angular, OpenIddict, Blazorise, MudBlazor) and what it removed. The newest entry matches `latest-versions.json` (`11.0.1`) and `global.json` (`11.0.100`). | Current | `docs/en/release-info/release-notes.md`; `latest-versions.json`; `global.json` |
| `docs/en/release-info/index.md` | The versioning and support policy: `major.minor.patch`, one major a year aligned to .NET, 2–4 minors, patches every 2–4 weeks, a two-year lifecycle (Active then LTS), the deprecation policy, the breaking-change policy, the one-major-at-a-time update path. Its release-schedule table still lists only `^10.0.0 Active` and `^9.0.0 LTS`, while 11.0 has shipped. | Outdated | `docs/en/release-info/index.md`; `docs/en/release-info/release-notes.md` |
| `docs/en/release-info/migration-guides/` (68 files) | One guide per version transition from `2.9.x → 3.0` to `10.x → 11.0`, plus the framework-specific ones (`identityserver-to-openiddict`, the `openiddict-*` set, `blazorise-2-0-migration`, `AutoMapper-To-Mapperly`, `MongoDB-Driver-2-to-3`, `jQuery-3-to-4`). The index's newest entry, `abp-11-0.md`, is present in the folder. | Current | `docs/en/release-info/migration-guides/` |
| `docs/en/package-version-changes.md` | The dependency ledger, newest block first: `11.1.0-rc.1` moves `ModelContextProtocol` to `1.1.0` and adds `Microsoft.Extensions.AI.Abstractions 10.3.0` and `ModelContextProtocol.AspNetCore 1.1.0` under PR `#26564`; `11.0.0-rc.1` moves 70+ packages to `11.0.0`; `10.8.0-rc.1` adds `Elastic.Clients.Elasticsearch` and `PDFsharp` and removes `NEST`, `Polly`/`Polly.Extensions.Http` and `itext7`. The `#26564` merge and the `Volo.Abp.AgentTools*` packages are both in the tree. | Current | `docs/en/package-version-changes.md`; commit `4c9fce6`; `framework/src/Volo.Abp.AgentTools/` |
| `docs/en/get-started/` (169 files) | One page per template family — single-layer, layered application, microservice, empty ASP.NET Core, MAUI, WPF, console — with the prerequisites (`pre-requirements.md`: .NET SDK, EF Core CLI, Node.js v20.11+, Yarn Classic, Docker, PowerShell, and Helm with NGINX Ingress and mkcert for microservice) and 160 images. | Current | `docs/en/get-started/`; `templates/` |
| `docs/en/solution-templates/` (232 files) | The structure guide for each template: `layered-web-application` (53 — authentication, background jobs and workers, BLOB storing, CORS, database configuration, DbMigrator, five deployment targets, Helm, health checks, logging, multi-tenancy, `main-components.md`, Swagger), `single-layer-web-application` (33), `microservice` (129 — gateways, distributed events, cache and locking, Aspire, gRPC, HTTP calls, monitoring, Helm), `application-module` (10), `modular-monolith`, `modern-vs-classic`, `guide.md`. | Current | `docs/en/solution-templates/` |
| `docs/en/deployment/` (8 files) | Running the delivered system outside a developer machine: clustered environment, production configuration, OpenIddict configuration, forwarded headers, SSL, distributed microservice deployment, optimization. | Current | `docs/en/deployment/`; `deploy/` |
| `docs/en/suite/` (17 files) | ABP Suite — the code generator. Its source is not in this repository; the folder documents installation, solution and module creation, CRUD generation, master-detail and many-to-many generation, template editing and package updates. | Current | `docs/en/suite/` |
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
| `docs/en/_deleted/` (14 files) and `docs/en/basic.md` | Retired getting-started pages (`getting-started.md` and its setup, create and run companions for both solution shapes, `bootstrap-modules.md`, the React Native getting-started pair) still present in the published tree, and `basic.md`, a one-line stub that forwards to `framework/ui/mvc-razor-pages/basic-theme.md`. | Outdated | `docs/en/_deleted/`; `docs/en/basic.md` |
| `docs/en/Blog-Posts/` (678 files) | One folder per release or event from 2018 to 2026, each with its `Post.md` and images: the announcement record of when each capability of this system landed and what it replaced. Historical evidence, not documentation of the current system. | Outdated | `docs/en/Blog-Posts/` |
| `docs/en/Community-Articles/` (2,074 files) | Third-party articles and walkthroughs, 2018 to 2026. Evidence of how the system is used and where its users get stuck; never authoritative about what the system does. | Outdated | `docs/en/Community-Articles/` |
| `docs/en/images/` (893 files) | The shared screenshot set the pages reference (`abp-overall-diagram.png`, and the account, identity, SaaS, CMS Kit and payment screen sets). | Current | `docs/en/images/` |

## Traceability

No `AN-NNN` anomaly is declared yet: the entry points here carry no anomaly of their own until the Anomalies stage decides which of them one sits on. This table is completed when those rows exist.

| Element | Traces From | Link Type | Traces To |
|---|---|---|---|
