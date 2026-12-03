## Document Control

Phase: Survey
Iteration: 1 (Cycle 1)
Status: Draft — produced for the end-of-Survey milestone review; not yet approved
Milestone Target: end-of-Survey (SBC)
Owner: Process Engineer

## Tailoring Overview

This project is built on an existing system, not on a blank page. The delivery is the **ABP Framework repository**: the framework packages (`framework/src`, `framework/test`), eighteen shipped modules (`modules/`), the Angular package workspace (`npm/ng-packs`), the application templates (`templates/`), the documentation site (`docs/`) and the low-code descriptor schemas (`schemas/low-code`). The work therefore starts with a sprint zero that reads that system — Survey, then Excavation, then Consolidation — and only then enters the RUP phases.

This Development Case is an **override delta** over the inherited IARI DC baseline. The baseline stands in full: the 26-role roster, the 16 CORE artifacts, the 6 OPTIONAL artifacts, the ownership rule and the canonical intensity matrix are not restated, not narrowed and not reassigned here. What follows is only what this project changes, and the evidence the change rests on.

**Organization baseline (assessed this iteration).** The team is the 26 agent roles of the baseline; no role is added, merged or dropped from the roster. Process maturity is low in the only sense that matters at project start: the roles have not yet worked together on this repository, and no prior Development Case exists. The existing system is large and mature — its own documentation, tests and conventions are far more detailed than anything this process will produce — so the process must sit *thin* on top of it and must never ask a role to re-derive what the repository already states.

**What makes this project's process different from a greenfield tailoring:**

1. **The reading comes first.** Three sprint-zero phases precede Inception, and the Discovery discipline is Critical in all three. No design, no plan and no risk assessment may assume a fact about the system that the System Inventory has not read from the code.
2. **The conventions already exist.** Code style, package versions, build scripts and CI are carried by the repository itself. The process references them by path and owner; it does not author competing guidance.
3. **The vocabulary is already defined.** The system's concepts are named in its own documentation under `docs/en/`. This is why the Glossary optional artifact does not fire (§5).
4. **The data is already modelled and migrated.** Eighteen modules each carry a `DbContext`, repositories and EF Core migrations. The Data Model optional artifact fires (§5).
5. **Business Modeling does not drive this system.** ABP is a general-purpose application framework; its behaviour is defined by its own architecture and API contracts, not by an organization's business processes. Business Modeling is INACTIVE (§3).

The whole arc this Development Case governs:

```plantuml
@startuml
title Development Case workflow — the sprint zero first, then the RUP phases
|Process Engineer|
start
:Assess the organization and the existing system's delivery;
:Read .iari/README.md and the repository tree;
:Draft the Development Case as a delta over the IARI baseline;
:Record the business-process-led and real-time verdicts;
:Record the OPTIONAL artifact triggers;
:Read the owner's contribution guides as evidence;
:Publish docs/CONTRIBUTING.md;
|Sprint zero roles|
:Survey — System Inventory;
:Excavation — recover architecture, data and use cases;
:Consolidation — complete the recovered set;
|RUP phase roles|
:Inception — LCO;
:Elaboration — LCA;
:Construction — IOC;
:Transition — PR;
|Process Engineer|
:Prepare Environment for the next iteration;
if (a finding, a change request or a lesson learned names the process?) then (yes)
  :Evolve the section it names;
else (no)
  :PRESERVED — the Development Case stands;
endif
stop
@enduml
```

**The deltas this project declares, and nothing else.** Every later section of this document is an instance of one of these six rows; the evidence column names what the delta was read from.

```plantuml
@startuml
title Development Case deltas and what they govern
skinparam classAttributeIconSize 0

package "IARI DC baseline (not restated)" {
  class Baseline26Roles as "26 active roles"
  class Baseline16Core as "16 CORE artifacts"
  class BaselineMatrix as "intensity matrix\nper phase"
  class Baseline6Optional as "6 OPTIONAL artifacts"
}

package "Project deltas — Development Case" {
  class DC1 as "DC-1 Discipline activation\nBusiness Modeling INACTIVE" <<delta>>
  class DC2 as "DC-2 Sprint zero\nSurvey then Excavation then Consolidation" <<delta>>
  class DC3 as "DC-3 OPTIONAL triggers\nfired / not fired" <<delta>>
  class DC4 as "DC-4 Tool references\nby path and owner" <<delta>>
  class DC5 as "DC-5 Guidelines\nCONTRIBUTING.md is the contract" <<delta>>
  class DC6 as "DC-6 Measurement policy\nwhat each metric decides" <<delta>>
}

package "Repository evidence (read, never edited)" {
  class OwnerBrief as ".iari/README.md"
  class OwnerGuide as "CONTRIBUTING.md\ndocs/en/contribution/index.md\nnpm/ng-packs/CONTRIBUTING.md"
  class ConvFiles as ".editorconfig\nDirectory.Build.props\nDirectory.Packages.props\nnpm/ng-packs/.prettierrc"
  class Tooling as "build/build-all.ps1\n.github/workflows/\nDirectory.Packages.props"
}

Baseline26Roles <.. DC1 : narrows
Baseline16Core <.. DC2 : orders
Baseline6Optional <.. DC3 : evaluates
BaselineMatrix <.. DC2 : fixes intensity
OwnerBrief --> DC1 : business-process-led
OwnerBrief --> DC2 : the delivery
OwnerGuide --> DC5 : evidence and conventions
ConvFiles --> DC5 : conventions taken as written
Tooling --> DC4 : referenced by path

note right of DC5
  The owner's guides are evidence of how the
  system was worked on. The project contract
  is docs/CONTRIBUTING.md, owned by the
  Process Engineer.
end note
@enduml
```

## Disciplines and Intensity

**Intensity: per the canonical matrix.** No level is assigned, restated or deviated from in this document. Survey, Excavation and Consolidation follow the Discovery- and Environment-weighted row the baseline fixes for the sprint zero; Inception, Elaboration, Construction and Transition follow the baseline row for the RUP phases. No deviation is proposed or granted.

**Discipline activation — deltas only:**

| Discipline | Delta | Evidence |
|---|---|---|
| Business Modeling | **INACTIVE** | `business-process-led = false`. ABP is a general-purpose .NET application framework: its behaviour is defined by its module system, its API contracts and its package layering, not by an organization's business processes. Read from `.iari/README.md` (the owner maintains the core framework) and the repository's own architecture (`framework/src`, `docs/en/framework/architecture/`). The Business Process Analyst therefore does not work in any phase of this project. |
| Discovery | **ACTIVE in the sprint zero only** — Survey, Excavation, Consolidation — and not thereafter | The baseline activates Discovery because this project is built on an existing system. It closes with Consolidation; Inception evolves what was recovered. |
| Capsule Designer | **does not work** | `real-time-system = false`. The framework *offers* real-time capability to applications that use it (`framework/src/Volo.Abp.AspNetCore.SignalR`, `modules/chat`), but its own behaviour has no hard deadline and no concurrent reactive state machine of its own; the SignalR surface is a transport the framework hosts, not a deadline the framework must meet. |
| All other eight disciplines | ALWAYS ACTIVE, per the baseline | — |

**Real-time verdict is auditable and revisable.** It was taken from the architecture as read in Survey. If Excavation's System Inventory reports a component whose correctness depends on a deadline (a scheduler bound, a lease expiry that changes behaviour, a real-time transport the framework itself must satisfy), the verdict is re-evaluated at the next Prepare Environment checkpoint and the Capsule Designer is activated from that iteration.

## Artifacts and Templates

**All 16 CORE artifacts are produced; none is omitted, relaxed or renamed.** Their primary owners are the baseline's, unchanged. For this project they are produced in the phase the inherited process produces them in, and the two that carry an existing system's material are filled by the reading, not invented:

| CORE artifact | This project's note |
|---|---|
| System Inventory *(sprint zero)* | The Discovery artifact: entry points, perimeter, anomalies, history and coverage of `framework/`, `modules/`, `npm/ng-packs`, `templates/`, `docs/`. Every recovered use case cites an `EP-NNN`; every recovered anomaly is `AN-NNN`. |
| Software Architecture Document | In Excavation the deployment view is recovered into it; the Deployment Model optional stays unfired until Elaboration re-evaluates it (§5). |
| Design Model | Carries the domain model and the packages/classes read from the source; the Data Model's entities are referenced from it, not duplicated. |
| Use-Case Model | Use cases recovered from entry points, one per process an entry point performs — never one per actor, never one per technical mechanism. |
| Supplementary Specification | Home of the cross-cutting constraints the framework enforces (unit of work and transaction boundary, audit, authorization, multi-tenancy filtering, localization), each `<<include>>`d from the use cases that depend on them. |
| Iteration Plan, Risk List | The Project Manager's; in Survey they are the project's first plan, including what the first contact did not do. |
| Test Case, Test Evaluation Summary | Trace to use cases and classes as the baseline requires; test *files* remain the existing `test/` trees, recorded in the Implementation Model, never re-upserted as artifacts. |
| User Documentation, Release Notes | The existing `docs/en/` tree is the system's documentation, read as evidence; the project's User Documentation is the artifact, written in its own phase. |
| Review Record, Change Request, Development Case, Vision | As the baseline defines them. |

**Templates.** Each artifact is written to the canonical section skeleton the service publishes for it; the Development Case does not restate those skeletons. Where a recovered artifact describes existing code, the template is filled from the source with `Source: <path>` and the lines read, not from invention.

**Tool configuration — referenced by path and by owning role, never restated, never described:**

| Path | Owning role |
|---|---|
| `.github/workflows/` (build, test, release, code scanning) | Integrator |
| `build/build-all.ps1`, `build/test-all.ps1`, `build/common.ps1`, `nupkg/unit_test.ps1` | Integrator |
| `Directory.Build.props`, `Directory.Build.targets`, `common.props`, `configureawait.props`, `global.json`, `Directory.Packages.props`, `NuGet.Config` | Software Architect (version and target resolution) |
| `framework/Volo.Abp.slnx`, `modules/README.md` module solutions, `npm/ng-packs/nx.json`, `npm/ng-packs/package.json` | Integrator |
| `.editorconfig`, `common.DotSettings`, `framework/Volo.Abp.sln.DotSettings`, `npm/ng-packs/.eslintrc.json`, `npm/ng-packs/.prettierrc`, `.prettierrc` | Implementer |
| `codecov.yml`, `deploy/`, `npm/publish-*.ps1` | Deployment Manager, with the Integrator for the release build |

## Optional Artifact Triggers

Each OPTIONAL artifact was evaluated against its baseline trigger condition, on this project's real facts. The recorded verdict is the set the service holds; this table is its rationale.

| OPTIONAL artifact | Verdict | Why, on this project's facts |
|---|---|---|
| **Data Model** | **FIRED** | The trigger is met twice over. The existing system is data-centric across eighteen modules, each carrying an `IDbContext`/`DbContext`, a repository set and EF Core migrations (`modules/identity`, `modules/audit-logging`, `modules/cms-kit`, `modules/docs`, `modules/background-jobs`, `modules/feature-management`, `modules/setting-management`, `modules/tenant-management`, `modules/permission-management`, `modules/openiddict`, `modules/identityserver`, `modules/blob-storing-database`, …). That is far more than ten entities. Data migration is in scope: the modules ship migration sets that must be read and, from Inception, changed. Both a schema and a migration path are therefore real, and the Database Designer owns the artifact. |
| Glossary | NOT FIRED | The glossary trigger is a specialist vocabulary needing **stakeholder-validated definitions**. This system's vocabulary (module, aggregate root, unit of work, repository, distributed event bus, feature, permission, tenant, dynamic proxy, bundling) is defined inside the repository itself, in `docs/en/framework/` and in the public type names of `framework/src`. A separate Glossary would duplicate that tree and would gate the project on validations the owner has not asked for. The recovered terms are cited to their source file instead. |
| Architectural Proof-of-Concept | NOT FIRED *(at this evaluation)* | The trigger requires the Elaboration phase plus a technical risk needing empirical validation. Survey is not Elaboration and the Risk List is the Project Manager's output later in this same iteration, so neither leg of the condition can hold yet. Re-evaluated at Elaboration's Prepare Environment checkpoint. |
| Deployment Model | NOT FIRED *(at this evaluation)* | The trigger requires the Elaboration phase. In the sprint zero the recovered deployment facts — `deploy/`, `docker-compose` files per module, the Helm/ Kubernetes material in `docs/en/solution-templates/microservice/`, `.github/workflows/publish-release.yml` — are recorded as the deployment view of the Software Architecture Document, which is where the baseline puts them. Re-evaluated at Elaboration, where a multi-node, multi-environment topology may well fire it. |
| User-Interface Prototype | NOT FIRED | The trigger is UX-critical work or UI complexity needing stakeholder validation **before implementation**. In Survey and in the sprint zero no UI is being designed: the UI surface is the existing Angular packages in `npm/ng-packs/packages` and the MVC/Blazor Razor assets in `framework/src`. Nothing is validated with the owner ahead of implementation because nothing is being implemented yet. |
| Test Plan | NOT FIRED | The trigger is formal delivery, regulatory audit or contractual test reporting. ABP is an open-source framework distributed through NuGet and npm under `LICENSE.md`; there is no regulator, no contractual test report and no audit board. Per-iteration testing scope therefore lives in the Iteration Plan, as the baseline's default states. |

The three NOT-FIRED-because-the-phase-has-not-arrived verdicts are not permanent: the triggers are re-evaluated at every iteration's Prepare Environment checkpoint, and a newly fired trigger is recorded before the role that produces it runs.

## Roles and Ownership

**The 26-role roster stands, with the baseline's ownership.** No role is merged, renamed or added, no CORE artifact changes primary owner. What this project changes is only which roles *work*, and the two rows of §3 account for both:

- **Business Process Analyst** — does not work: Business Modeling is INACTIVE for this project.
- **Capsule Designer** — does not work: `real-time-system = false`.
- **Software Archaeologist** — works harder than the baseline default, and only in the sprint zero: Critical in Survey, Excavation and Consolidation, then closes.

That leaves 24 working roles. The roles whose work this project's shape makes most load-bearing are named here so no later plan has to guess:

| Role | Why this project leans on it |
|---|---|
| Software Archaeologist | Everything downstream rests on the System Inventory's reading of a very large code base. |
| Software Architect | The recovered architecture must be stated as the system's own layering and module graph, not idealized. |
| Database Designer | The Data Model trigger fired; eighteen contexts and their migrations are the material. |
| Integrator | The existing build (`build/`, `.github/workflows/`) is the only way anyone learns whether the read system actually builds. |
| Process Engineer | This document, the contribution guide, and the per-iteration process support. |

**Repository files owned under this process.** Two documents live in the repository rather than as artifacts, each with one owner: `docs/CONTRIBUTING.md` (Process Engineer — this role; it is the project's contribution contract) and the branching and deployment strategies the Configuration Manager and the Deployment Manager write in their own phases. The owner's own contribution guides — `CONTRIBUTING.md`, `docs/en/contribution/index.md`, `npm/ng-packs/CONTRIBUTING.md` — are **not** owned by this process: they are evidence of how the existing system was worked on, they are read, and they are not edited without the stakeholder's word (§7).

## Guidelines and Procedures
**Where the guidelines live.** Guideline *content* — code conventions, test conventions, review checks — is not written in this document. It lives in, and is referenced from, two places:

1. `docs/CONTRIBUTING.md` — the project’s contract, owned by this role, published before any other role works. It states how a change is requested and labelled, where the branching and deployment rules are, and which conventions the kept code follows, each convention taken as written from the file that establishes it (`.editorconfig`, `npm/ng-packs/.prettierrc`, the repository’s build and test scripts, and the owner’s Angular development guide).
2. The configuration files themselves, by path and owner as listed in §4. A role that needs the code style opens `.editorconfig`; a role that needs the target framework opens `global.json` and `Directory.Packages.props`. Neither this document nor the contribution guide restates their content, because a restatement drifts the moment the file changes.

**Process configuration architecture.** The tailoring is assembled, not authored from scratch:

```plantuml
@startuml
title Process configuration — library, baseline, project delta, referenced files
skinparam componentStyle rectangle

package "RUP library" {
  [Disciplines and phases] as LIB1
  [Artifact and template catalog] as LIB2
}

package "IARI DC baseline (inherited, not restated)" {
  [26 roles / 16 CORE / 6 OPTIONAL] as BASE1
  [Canonical intensity matrix] as BASE2
}

package "Project process configuration" {
  component [Development Case\n(Survey deltas)] as DC
  component [docs/CONTRIBUTING.md\n(the contract, Process Engineer)] as CG
}

package "Referenced, never restated" {
  component [.github/workflows/*.yml] as CI
  component [build/build-all.ps1\nbuild/test-all.ps1] as BUILD
  component [Directory.Packages.props\nglobal.json] as VER
  component [.editorconfig\ncommon.DotSettings] as CSCONV
  component [npm/ng-packs/.eslintrc.json\n.prettierrc] as NGCONV
  component [docs/BRANCHING_STRATEGY.md\n(Configuration Manager)] as BR
  component [docs/DEPLOYMENT_STRATEGY.md\n(Deployment Manager)] as DEP
}

LIB1 --> BASE2
LIB2 --> BASE1
BASE1 --> DC
BASE2 --> DC
DC --> CG : points to
DC ..> CI : Integrator
DC ..> BUILD : Integrator
DC ..> VER : Architect resolves
DC ..> CSCONV : Implementer
DC ..> NGCONV : Implementer
CG ..> BR : pointer
CG ..> DEP : pointer

note bottom of DC
  The Development Case names a path and the role that owns it.
  It never records whether the file exists or how it runs.
end note
@enduml
```

**Iteration procedure — the Environment discipline’s three activity clusters.**

1. *Prepare for project* (done, this iteration): this document, the classification records, the OPTIONAL verdicts, and the contribution guide.
2. *Prepare for iteration* (every iteration, first discipline of the phase): read this document, re-evaluate the two classifications and the six OPTIONAL triggers against what the previous iteration produced, evolve the sections a finding or a change request names, and confirm the artifact scope for the phase about to run. A phase does not start while this checkpoint is open.
3. *Support during iteration* (continuous): answer process questions, resolve template ambiguity by pointing at the canonical skeleton, and record a process defect as a change request of nature `process-defect` rather than as an opinion.

**Measurement policy — this project’s, not the baseline’s.** Two quantities are measured and no others: **tokens consumed** and **elapsed time**, the latter split into **agent time** and **human queue time**. What this project *does* with them is the delta:

| Quantity | The decision it enables here | Who reads it |
|---|---|---|
| Tokens consumed per iteration, by discipline | Which discipline is re-reading the existing system most expensively. This repository is very large and its artifact surface is expensive to re-read each phase; when one discipline’s spend climbs while its phase’s exit criteria do not move, the process is at fault, not the work, and this document is where it gets fixed — by narrowing what that discipline re-reads, not by cutting declared scope. | Process Engineer, Project Manager |
| Elapsed agent time per iteration | Whether an iteration is stuck on work or merely large. A long agent time on one artifact means the template or the input is wrong; it is a process finding. | Process Engineer |
| Elapsed human queue time (days, waiting — never added to agent time) | Whether the stakeholder’s gate is the bottleneck. Each gate is a risk with a ceiling of 14 days, bounded in the Risk List by the Project Manager; if actual queue time approaches it, the process suspends and the process engineer escalates rather than filling the gap. | Process Engineer, Project Manager, Management Reviewer |

**No process budget is declared for this project.** No token ceiling, iteration count or calendar date has been given by the stakeholder, so none is recorded, implied or forecast. Spend is measured and reported; scope is never trimmed to fit an estimate nobody gave.

**Version policy — deferred one phase, deliberately.** The enterprise version policy (framework target and any pinned library, with LTS-only status) is recorded as a formal pin when the System Inventory has read what the system actually runs on — `global.json`, `Directory.Packages.props`, `latest-versions.json` and the per-module `Directory.Packages.props`. Recording it before that reading would be a guess dressed as a policy. It is formalized at Inception and the Software Architect anchors it in the Software Architecture Document, where it governs over the registry’s “latest”.

**The owner’s contribution guides — evidence, not instruction.** Five of them were read in Survey:

| File | What it establishes for this project |
|---|---|
| `CONTRIBUTING.md` | The repository’s entry point: it points into the contribution guide. |
| `docs/en/contribution/index.md` | How a change is proposed and discussed on GitHub issues; the fork → `build/build-all.ps1 -f` → change with tests → pull-request workflow; resource localization through `abp translate`. |
| `docs/en/contribution/angular-ui.md` | The Angular UI workspace: the containers it needs, the DbMigrator, `abp install-libs`, the Nx `dev-app` with local package references, and running the affected package’s tests. |
| `npm/ng-packs/CONTRIBUTING.md` | The Angular commit-message format with its type and scope vocabulary; tests with every change. |
| `npm/ng-packs/guides/DEVELOPMENT_GUIDE.md` | The Angular package layout, file-naming case rules, and the component, service, routing, state, form and test patterns the kept UI code follows. |

Under this process they are evidence of how the system was worked on. Their code and test conventions are taken as written into `docs/CONTRIBUTING.md`, each citing the file that establishes it; their rules for requests, labels and reviews are recorded there as they wrote them, beside the rule that supersedes them. The workspace setup in `angular-ui.md` is cited there as where the repository states how the system is run locally — the build and test entry points it invokes stay the Integrator’s.

**The stakeholder’s decision on the owner’s root guide (2026-12-03).** Asked whether one line could be added at the top of `CONTRIBUTING.md` pointing to `docs/CONTRIBUTING.md`, with his own text left word for word underneath, the stakeholder answered: *"Yes."* The line is at the top of `CONTRIBUTING.md`; the two lines he wrote follow it unchanged. `docs/en/contribution/index.md` and `npm/ng-packs/CONTRIBUTING.md` stand as he wrote them. This decision is not revisited.

**Open: whether the other owner guides get the same one line.** `docs/en/contribution/index.md`, `docs/en/contribution/angular-ui.md` and `npm/ng-packs/CONTRIBUTING.md` carry neither this process’s section nor a first line pointing to `docs/CONTRIBUTING.md`, and the stakeholder’s decision above names only the root guide. The question is put to him this iteration; whichever way he answers, it is recorded in this section and not asked again, and a guide he declines to have touched stays word for word as he wrote it.
