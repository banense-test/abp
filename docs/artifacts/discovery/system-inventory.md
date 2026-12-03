## Document Control

Phase: Survey
Status: Draft — Documentation is written this iteration; Perimeter, Technology and Size, Persistent Data, History, Anomalies, Priorities and Coverage are written by the stages that follow
Milestone Target: end-of-Survey (SBC) — not yet achieved
Owner: Software Archaeologist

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

No `EP-NNN` entry point and no `AN-NNN` anomaly is declared yet: the entry points are written by the Perimeter stage and the anomalies by the Anomalies stage. This table carries their rows once those sections exist.

| Element | Traces From | Link Type | Traces To |
|---|---|---|---|
