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

Documentation is written in full for this iteration.

## Traceability

No `AN-NNN` anomaly is declared yet: the entry points here carry no anomaly of their own until the Anomalies stage decides which of them one sits on. This table is completed when those rows exist.

| Element | Traces From | Link Type | Traces To |
|---|---|---|---|
