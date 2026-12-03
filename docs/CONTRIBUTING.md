## Working with IARI

For how a change is requested, labelled and reviewed in this repository, this file holds over any other guide in it.

```plantuml
@startuml
title How a change moves through this repository, per docs/CONTRIBUTING.md

|Any contributing role|
start
:Open an issue stating what should change and why;
:Declare a severity label by consequence;

|Change Control Manager|
:Apply the change-request label and the logged state;
:Assign priority by urgency, and nature;
if (architectural impact?) then (yes)
  :Park it for the Software Architect;
  |Software Architect|
  :Concurs or rejects;
  |Change Control Manager|
else (no)
endif
if (approved?) then (yes)
  :Approve, and name the executing role in an assigned label;
  |Implementer|
  :Work on a branch named as docs/BRANCHING_STRATEGY.md states;
  :Change the code, its test, and the artifact it belongs to, in one change;
  :Hand off for review;
  |Code Reviewer|
  :Check trace, conventions, tests, scope, the record, and state-not-opinion;
  if (all six checks pass?) then (yes)
    |Integrator|
    :Merge to the integration line;
    |Change Control Manager|
    :Close the change request as complete;
  else (no)
    |Implementer|
    :Correct and hand off again;
  endif
else (no)
  |Change Control Manager|
  :Close it rejected, or defer it to the next iteration or release;
endif

|Process Engineer|
:Record a broken process invariant as a process-defect change request;
stop

legend right
  Two axes never derived from each other:
  severity states the consequence,
  priority states the urgency.
  A convention the change cannot follow
  is a change request against the owning file,
  never an argument in the review.
endlegend
@enduml
```

### 1. Requesting and labelling a change

Every change in this repository starts as a change request: an issue that states what should change and why, and that carries the labels below. A change is not started, reviewed or merged before it is a labelled issue. The role that executes an approved change request is named by its `assigned:<role-kebab>` label; if no such label is on the issue, no role is authorised to execute it.

A change request carries, as independent axes, a `severity:*` label declared by whoever submits it and a `priority:*` label assigned by the Change Control Manager. Severity states the consequence; priority states the urgency. They are never derived from one another.

| Label | Means | Raised by | Read by |
|---|---|---|---|
| `change-request` | The issue is a change request. Every change request carries it. | Change Control Manager, Tester | Capsule Designer, Database Designer, Designer, Implementer, Process Engineer, Reviewer, Test Manager, Tester, Change Control Manager, Software Architect |
| `cr:new` | State of a change request: new. | Change Control Manager | nobody |
| `cr:logged` | State of a change request: logged, waiting for triage and for the decision. | Change Control Manager, Tester | Change Control Manager |
| `cr:approved` | State of a change request: approved. The role its `assigned:` label names executes it. | Change Control Manager | Capsule Designer, Database Designer, Designer, Implementer, Process Engineer, Change Control Manager |
| `cr:assigned` | State of a change request: assigned. | Change Control Manager | nobody |
| `cr:complete` | State of a change request: complete. The correction is verified and the issue is closed. | Change Control Manager | nobody |
| `cr:rejected` | State of a change request: rejected. The issue is closed. | Change Control Manager | nobody |
| `cr:hold` | State of a change request: on hold. | Change Control Manager | nobody |
| `cr:deferred-next-iteration` | State of a change request: deferred to the next iteration. | Change Control Manager | nobody |
| `cr:deferred-next-release` | State of a change request: deferred to the next release. The issue is closed. | Change Control Manager | nobody |
| `assigned:<role-kebab>` | The role that executes an approved change request, its name in kebab-case. | Change Control Manager | Capsule Designer, Database Designer, Designer, Implementer, Process Engineer |
| `severity:blocker` | Fatal: the product, its build or its integration cannot be used. | Tester, Configuration Manager, Integrator, Change Control Manager | Configuration Manager, Integrator |
| `severity:major` | A major function is not performed. | Tester, Change Control Manager | nobody |
| `severity:minor` | The function works; a minor annoyance. | Tester, Configuration Manager, Change Control Manager | nobody |
| `severity:trivial` | Cosmetic: no function is affected. | Tester, Change Control Manager | nobody |
| `priority:critical` | Urgent (resolve immediately). Holds the release. | Change Control Manager | Change Control Manager, Reviewer, Tester |
| `priority:high` | High. Holds the release. | Change Control Manager | Change Control Manager, Reviewer, Tester |
| `priority:medium` | Normal. Does not hold the release. | Change Control Manager | Change Control Manager |
| `priority:low` | Low. Does not hold the release. | Change Control Manager | Change Control Manager |
| `nature:defect` | Nature of the change: a defect. | Tester, Configuration Manager, Integrator, Change Control Manager, IARI | Reviewer, Test Manager, Tester, Implementer |
| `nature:enhancement` | Nature of the change: an enhancement. | Integrator, Change Control Manager | nobody |
| `nature:new-feature` | Nature of the change: a new feature. | Change Control Manager | nobody |
| `nature:refactoring` | Nature of the change: a refactoring. | Change Control Manager | nobody |
| `impact:architectural` | Impact of the change: architectural. The Software Architect decides on it before it is approved. | Change Control Manager | Change Control Manager |
| `impact:local` | Impact of the change: local. | Change Control Manager | nobody |
| `impact:cross-cutting` | Impact of the change: cross-cutting. | Change Control Manager | nobody |
| `needs-architect-review` | The change request is parked until the Software Architect decides on it. | Change Control Manager | Software Architect, Change Control Manager |
| `architect:concurs` | The Software Architect concurs with the change request parked for its decision. | Software Architect | Change Control Manager |
| `architect:rejects` | The Software Architect rejects the change request parked for its decision. | Software Architect | Change Control Manager |
| `ready-for-review` | On a branch: its work is handed off for code review. | Implementer | Code Reviewer, Integrator, Reviewer |
| `handoff:release-notes` | The issue is the release summary of an iteration, handed off for the Release Notes and the release tag. | Integrator | Configuration Manager |
| `iteration-close` | The issue is the closing summary of an iteration. | Integrator | nobody |
| `missing-approval` | Gate failure: the review has not approved. | Configuration Manager | nobody |
| `ci-broken-on-main` | Gate failure: the pipeline is red on the default branch. | Configuration Manager | nobody |
| `release-blocker` | The gate failure blocks the release baseline. | Configuration Manager | nobody |
| `naming-violation` | A branch name breaks the naming convention. | Configuration Manager | nobody |
| `integration-regression` | A merge left the integration line or the default branch red. | Integrator | nobody |
| `integration-blocked` | A pull request the Integrator could not merge. | Integrator | nobody |
| `missing-dependency` | An artifact the integration depends on is missing. | Integrator | nobody |
| `production-break` | A merged hotfix broke the default branch after the merge. | Integrator | nobody |
| `self-audit` | IARI's self-audit found that a role broke a process invariant. | IARI | IARI |
| `process-defect` | A defect of the process: a role broke one of its invariants. | IARI | nobody |

**The owner's rules that this section replaces, as the owner wrote them.** These are recorded here, with the file each is in, so that no role has to open the owner's guide to know which of its rules still govern a project change. Where a rule below conflicts with this section, this section governs.

| The rule as the owner wrote it | File it is in |
|---|---|
| "Before making any change, please discuss it on the [Github issues](https://github.com/abpframework/abp/issues). In this way, no other developer will work on the same issue and your PR will have a better chance to be accepted." | `docs/en/contribution/index.md` |
| "You can always send pull requests to the GitHub repository." — fork, build, change, open a pull request | `docs/en/contribution/index.md` |
| "If you find any bug, please [create an issue on the Github repository](https://github.com/abpframework/abp/issues/new)." | `docs/en/contribution/index.md` |
| "If you have a feature idea for the framework or modules, [create an issue](https://github.com/abpframework/abp/issues/new) on Github or attend to an existing discussion." | `docs/en/contribution/index.md` |
| "The contribution guide is available at [contribution guide](docs/en/contribution/index.md)." | `CONTRIBUTING.md` |
| "This guide is aims to help anyone wants to contribute to the project." — and its scope: articles to abp.io/community, code contribution, resource localization, bug reports | `docs/en/contribution/index.md` |
| "Before sending a pull request for Angular UI changes, please also read the main [Contribution Guide](index.md)." | `docs/en/contribution/angular-ui.md` |
| "Commit your changes and open a pull request on GitHub, referencing the related issue." | `docs/en/contribution/angular-ui.md` |

**Where the owner's text now sits.** The owner granted, on 2026-12-03, one line at the top of each of his contribution guides — `CONTRIBUTING.md`, `docs/en/contribution/index.md`, `docs/en/contribution/angular-ui.md` and `npm/ng-packs/CONTRIBUTING.md` — pointing to this file, with his own text word for word underneath. That line is the only text this process added to any of them; `npm/ng-packs/guides/DEVELOPMENT_GUIDE.md` was not part of the request and stands exactly as he wrote it. The rules tabled above are his, unedited, and remain the record of how the existing system was contributed to.

### 2. Where the branching and deployment rules are

This file does not state the branching or the deployment rules, because each is owned by the role that writes it and each is one document to keep current rather than two:

- Branching, baselining and the release tag: `docs/BRANCHING_STRATEGY.md`, owned by the Configuration Manager. A branch that breaks the naming convention it states is reported under the `naming-violation` label rather than corrected in review.
- Deployment topology, environments and the production procedure: `docs/DEPLOYMENT_STRATEGY.md`, owned by the Deployment Manager; in Elaboration and after, `docs/DEPLOYMENT_MODEL.md` when the Deployment Model fires.
- Per-iteration and per-release scope: the Iteration Plan and the Release Notes, owned by the Project Manager and the Deployment Manager.

The repository already carries the machinery these documents govern, and each piece has one owning role: the CI pipelines in `.github/workflows/` and the build and test scripts in `build/` belong to the Integrator; `deploy/` and the npm publishing scripts in `npm/` belong to the Deployment Manager. Whoever changes one of those files changes it as a change request against the role that owns it.

Running the system locally is not a rule this file states either: the owner states the workspace setup — the containers the sample backend needs, the DbMigrator, `abp install-libs`, the Angular `dev-app` and its local package references — in `docs/en/contribution/angular-ui.md`. That guide is read as evidence of how the workspace is run; the build and test entry points it invokes remain the Integrator's.

### 3. Code conventions

The conventions below are the ones the kept code already follows. Each is taken as written from the file that establishes it: this file does not restate their content, because a restatement drifts the moment the file changes. A contributor opens the file.

| What it governs | File | Stated there as |
|---|---|---|
| C# and Razor indentation, brace placement, using order, var and modifier preferences, namespace form, member bodies | `.editorconfig` | "EditorConfig is awesome" — the property set under `[*.cs]`, including `indent_style = tabs`, `csharp_new_line_before_open_brace = object_collection_array_initializers, methods, control_blocks, types, lambdas`, `dotnet_sort_system_directives_first = true`, `csharp_style_namespace_declarations = file_scoped`, and `csharp_preferred_modifier_order` |
| C# language level, nullable and warning posture, assembly metadata, build-wide properties | `Directory.Build.props`, `Directory.Build.targets`, `common.props`, `common.test.props`, `configureawait.props` | the property groups and analyzer settings those files declare |
| ReSharper and Rider code style | `common.DotSettings`, `framework/Volo.Abp.sln.DotSettings` | the layered settings those files carry |
| Package versions and the target framework | `Directory.Packages.props`, `global.json`, `NuGet.Config`, `latest-versions.json` | the central package versions and the SDK pin declared there; the version policy of this project is anchored by the Software Architect in the Software Architecture Document |
| Angular and TypeScript style, formatting and lint rules | `npm/ng-packs/.eslintrc.json`, `npm/ng-packs/.prettierrc`, `npm/ng-packs/tsconfig.base.json`, `.prettierrc` | the rule sets those files declare |
| Angular workspace layout, file naming, component and service patterns | `npm/ng-packs/guides/DEVELOPMENT_GUIDE.md` | "Use kebab-case for file names"; "Use PascalCase for class names"; "Use camelCase for variables and methods"; "Use UPPER_SNAKE_CASE for constants"; "Set `changeDetection: ChangeDetectionStrategy.OnPush` explicitly on every component"; "Prefer signal `input()` / `output()` / `model()` over `@Input` / `@Output`"; the package layout under `src/lib/` — `components`, `services`, `models`, `enums`, `guards`, `resolvers`, `defaults`, `tokens`, `utils`, `validators` — and the `config/`, `proxy/`, `common/`, `admin/` sub-package form |
| Commit message shape for the Angular workspace | `npm/ng-packs/CONTRIBUTING.md` | "Each commit message consists of a **header**, a **body** and a **footer**. The header has a special format that includes a **type**, a **scope** and a **subject**: `<type>(<scope>): <subject>`"; "Any line of the commit message cannot be longer 100 characters!"; the type vocabulary — `build`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `style`, `test`, `chore`; the scope vocabulary — the npm package names plus `packaging`, `scripts`, `template`, `changelog`; a revert begins with `revert:` |

### 4. Test conventions

The test material is the repository's own. The trees are `framework/test/` (one test project per framework package, each named `Volo.Abp.<Package>.Tests`), the per-module `test/` folders in `modules/`, and the Angular specs beside the packages in `npm/ng-packs/packages/`. Test files are code: they are changed by a change request like any other file and are never re-published as artifacts.

- "Make the necessary changes, including unit/integration tests." — `docs/en/contribution/index.md`
- "Before you commit, please ensure that your code passes the existing unit tests. New features should be accompanied by new tests. Every commit should contain only the changes related to the subject of that commit." — `npm/ng-packs/CONTRIBUTING.md`
- "Run any relevant tests for the affected packages (for example, via Nx)." — `docs/en/contribution/angular-ui.md`; a change that touches one Angular package runs that package's specs, not the whole workspace.
- "Test components in isolation"; "Mock external dependencies" — `npm/ng-packs/guides/DEVELOPMENT_GUIDE.md`, Testing section. Angular specs follow that shape, written beside the file they exercise.
- The build and test entry points are `build/build-all.ps1`, `build/test-all.ps1` and `nupkg/unit_test.ps1`, owned by the Integrator; coverage reporting is `.github/workflows/` and `codecov.yml`.
- A test verifies an element of the design or a requirement and cites it by its identifier; a test that only exercises a helper is recorded under the class or file it exercises.

### 5. What a review checks

A change is reviewed when its branch carries `ready-for-review`. A review checks exactly these, and nothing about the reviewer's taste:

1. **Trace.** Every element the change adds or alters cites what it comes from — a declared requirement, a use case, an entry point of the existing system, or the source anchor it was read from. An element with no upstream is not approvable.
2. **Conventions.** The change conforms to the files listed in section 3. A convention the change cannot follow is raised as a change request against that file's owner, never argued in the review.
3. **Tests.** New behaviour arrives with a test that fails before it and passes after. A change that cannot be tested states why in its issue before review starts.
4. **Scope.** The change does what its approved change request says. Anything else it wants is a separate change request; a reviewer does not approve an unrequested expansion, and does not reject a change for the absence of a feature nobody requested.
5. **The record.** The artifact the change belongs to is updated in the same change, not deferred: a design change without its Design Model row, or a requirement change without its Use-Case Model entry, fails this check.
6. **State, not opinion.** Findings are recorded against the artifact with the criterion they meet, and closed by the same reviewer that recorded them. A review never records the current state of a pipeline, a build or an issue as a judgement of its own.

Nothing in this section overrides the branching and deployment rules of section 2 or the conventions of section 3. Where this file and the owner's guides disagree on how a change is requested, labelled or reviewed, this file governs; where they agree, the owner's file is the source and is cited as such above.
