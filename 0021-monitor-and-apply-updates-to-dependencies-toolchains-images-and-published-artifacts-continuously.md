---
number: 21
title: Monitor and apply updates to dependencies, toolchains, images and published artifacts continuously
date: 2026-12-11
status: accepted
tags:
- dependencies
- security
- supply-chain
- maintenance
- ci-cd
links:
- target: 20
  kind: relatesto
- target: 12
  kind: relatesto
- target: 14
  kind: relatesto
- target: 17
  kind: relatesto
- target: 18
  kind: relatesto
---

# 21. Monitor and apply updates to dependencies, toolchains, images and published artifacts continuously

Date: 2026-12-11

## Status

Accepted

## Context

ADR 20 pins every build and deployment input to an exact, immutable version. Pinning makes builds reproducible, but it also means nothing is updated unless someone updates it. Fixes and security patches published for a framework, SDK, base image, CI/CD action or package do not reach the application on their own. A pinned input that is never revisited ages silently, accumulates known vulnerabilities and eventually reaches end of support, after which no fix will ever be published for it.

The same applies to the artifacts the projects produce. A released container image or package is immutable (ADR 14, ADR 17), so a vulnerability in a library or base layer it contains stays in that version forever. The only remedy is to release a new version built from updated inputs.

The projects span several stacks (.NET, Angular and Python), are hosted on GitHub and are maintained by a small team. Updates therefore have to be discovered automatically, arrive as small reviewable changes and be validated by the existing pipelines, so that keeping the stack current is routine work rather than an occasional, risky migration.

ADR 20 states that an automated tool opens update pull requests, but it does not define what must be monitored, how quickly updates are applied, how major upgrades and end of support are handled, or how the projects' own artifacts are kept free of known vulnerabilities. This ADR defines that process without changing the pinning rules of ADR 20.

The decision is independent of language and platform. The section *Application to the current stack* states how it applies to the technologies in use and to GitHub.

## Decision

Every repository continuously monitors all of its versioned inputs and its published artifacts for new versions and known vulnerabilities, and applies updates through regular, validated pull requests within defined time limits.

### What is monitored

Each repository covers every category of input it uses:

- third-party packages, direct and transitive;
- application frameworks, such as .NET, Angular or a Python web framework;
- SDKs, runtimes and language versions;
- container base images and images used in Compose files, CI jobs and services;
- CI/CD actions, reusable workflows and runner images;
- build, test and development tools, such as linters, code generators and CLI tools;
- the artifacts the repository publishes, such as container images and packages, in every version currently deployed.

### How updates are discovered

- **Automated version updates.** An automated update tool opens pull requests for every supported ecosystem in the repository on a fixed weekly schedule. Updates are grouped per ecosystem to limit noise. Non-security updates wait a cooldown of a few days after publication, so that newly published and possibly compromised releases are not adopted immediately.
- **Vulnerability alerts.** The dependency graph and vulnerability alerts are enabled, and security update pull requests are opened as soon as an advisory is published, outside the weekly schedule.
- **Pull request gate.** Pull requests that add or change dependencies are checked against known vulnerabilities. The check blocks the merge when a vulnerability of high or critical severity is introduced.
- **Artifact scanning.** Published artifacts that are currently deployed are scanned for known vulnerabilities at least weekly, because new advisories appear for content that has not changed. Results are reported in the repository's security overview.
- **Lifecycle review.** Inputs that the automated tool cannot update, such as runtime version files, runner labels or tools installed by scripts, are listed in the repository. Every quarter they are reviewed together with the end-of-support dates of all frameworks, SDKs, runtimes and base images in use. Each finding becomes a tracked issue.

### How updates are applied

All updates follow ADR 20: they change exact versions, digests or commit SHAs through a pull request that runs the normal validation pipeline. Nothing is updated outside a pull request, and update pull requests are never merged automatically: each one is reviewed and merged by a person, even when the pipeline passes.

| Update type | Handling | Time limit |
| --- | --- | --- |
| Security fix, critical severity | Prioritised over feature work | 7 days after the alert |
| Security fix, high severity | Prioritised over feature work | 30 days after the alert |
| Security fix, medium or low severity | Applied in the regular cycle | Next regular cycle |
| Patch and minor updates | Reviewed and merged in the regular cycle | Within the weekly cycle |
| Major updates of packages, frameworks, SDKs and runtimes | Planned as a work item, because they may require code changes and migration steps that the automated tool does not perform | Before the version in use reaches end of support |

Only versions under active support are used. Where a technology offers long-term support releases, they are preferred. A version is replaced before its end-of-support date, not after.

An alert that does not apply, for example because the vulnerable code path is not used, may be dismissed only with a recorded justification. A fix that cannot be applied within its time limit is recorded as a tracked issue with the reason and a mitigation.

### Published artifacts

Released versions are never rebuilt or overwritten (ADR 14, ADR 17). When an update fixes a vulnerability that affects a released artifact, a new version is released through the normal release process and promoted in place of the affected one, with the fix recorded under `Security` in the changelog (ADR 12). Pre-release builds (ADR 18) pick up merged updates on the next integration into `develop`.

Each repository is built through its pre-release pipeline at least monthly, even without code changes, to confirm that the pinned inputs still build and pass validation.

### Ownership

Each repository has a named owner responsible for triaging update pull requests and alerts within the time limits above. Update pull requests are not left open beyond one regular cycle: they are merged, closed with a reason, or replaced by a tracked issue.

### Application to the current stack

GitHub is the platform in use, and Dependabot is the automated update tool, configured in `.github/dependabot.yml` in each repository.

| Input | Monitoring |
| --- | --- |
| NuGet packages | Dependabot `nuget` ecosystem; transitive packages through the committed `packages.lock.json`. |
| .NET SDK | Dependabot `dotnet-sdk` ecosystem for `global.json`. Major .NET versions are planned upgrades that target an LTS release. |
| npm packages and Angular | Dependabot `npm` ecosystem. Angular major versions are planned upgrades performed with `ng update`, which applies the framework's migrations, and stay within Angular's supported versions. |
| Node.js version | Lifecycle review of the repository version file and of the version used in CI. |
| Python packages | The Dependabot ecosystem matching the project's package manager, such as `pip` or `uv`, with its lock file committed. |
| Python version | Lifecycle review of the repository version file and of the version used in CI. |
| Docker images | Dependabot `docker` and `docker-compose` ecosystems, which update the tag and the digest together. |
| GitHub Actions | Dependabot `github-actions` ecosystem, which updates the commit SHA and the version comment. Runner labels are covered by the lifecycle review. |
| Vulnerability alerts | Dependency graph, Dependabot alerts and Dependabot security updates enabled in every repository. |
| Pull request gate | `actions/dependency-review-action` on pull requests, failing on high or critical severity. |
| Published images | A scheduled workflow scans the deployed image versions by digest, for example with Trivy, and uploads the results to code scanning. |

## Consequences

- Fixes and security patches reach the applications regularly while the reproducibility and supply-chain guarantees of ADR 20 are preserved, because every update is still an explicit, validated pull request.
- Vulnerabilities are detected both in new changes and in artifacts that are already deployed, and the response time depends on severity rather than on when someone happens to notice.
- Frameworks, SDKs, runtimes and base images are replaced before they lose support, so no project is left on a version that will never receive another fix.
- Small, frequent updates are easier to review and to roll back than large, occasional upgrades.
- Every update requires a human review, which keeps control over what enters the build but means pull requests accumulate if reviews are not done each cycle.
- Weekly update pull requests, alert triage and the quarterly review are a permanent maintenance cost that must be planned for, even though grouping and cooldowns keep it small.
- The quality of the automated tests determines how safely updates can be merged; weak coverage turns each update into manual verification.
- Major upgrades still require planned engineering work; the automated tool only signals them.
- Fixing a vulnerability in a released artifact requires a new release, which adds versions and changelog entries.
- Inputs not covered by the automated tool depend on the discipline of the quarterly review.
- The process relies on GitHub and Dependabot features; moving to another platform requires mapping each monitoring rule to equivalent tooling.
