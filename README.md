# RotatingAssetHealthMesh

**Status: candidate; product readiness and implementation are deferred.**

RotatingAssetHealthMesh is a proposed hardware-plus-software condition-monitoring product for rotating industrial equipment. Its concept combines vibration, magnetic-field, temperature, and motor-current sensing, with a possible progression toward fault-pattern detection, failure prediction, maintenance decision support, and later remaining-useful-life (RUL) and root-cause analysis.

This repository currently provides a prepared engineering foundation and product documentation only. It does **not** ingest industrial telemetry, diagnose equipment faults, predict failures, calculate RUL, or recommend maintenance actions. No sensor hardware, calibrated installation, operator pilot, labeled fault history, or validated performance baseline is connected.

## Product boundary and readiness

The product remains deferred until the following are evidenced:

- A named accountable owner and first asset operator/design partner, with selected asset type, model, and operating regime.
- Sensor specifications, placement, calibration, environmental ratings, sampling, edge/gateway architecture, and industrial protocol requirements.
- Clear responsibility for hardware manufacturing, installation, maintenance, replacement, cybersecurity, and functional safety.
- Lawful rights to telemetry and maintenance-history data, with defined data quality, time alignment, asset identity, and retention.
- Representative normal and fault operating data with traceable labels, a fault taxonomy, and documented limitations.
- Baselines and measurable acceptance thresholds for alert precision/recall, false alarms, warning lead time, downtime, and maintenance cost.
- Human approval for maintenance decisions. Autonomous equipment control and safety-interlock behavior are out of scope without a separately validated safety case.
- Reproducible sensor/edge/cloud tests, failure-mode analysis, security testing, and independent pilot validation.
- Evidence of non-overlap with adjacent portfolio products and an approved hardware-support, deployment, distribution, and naming strategy.

## What this repository does not claim

- No validated sensor accuracy or fault-detection performance.
- No failure-prediction or remaining-useful-life accuracy.
- No safety certification, production deployment, or operational savings.
- No autonomous machinery control or replacement of existing protective systems.

## Naming

**RotatingAssetHealthMesh is provisional.** Trademark, domain, package-registry, social-handle, and commercial clearance have not been established. Do not treat the repository slug as a cleared product brand.

## Documentation

- [Product positioning, scope, and readiness gates](docs/project-positioning.md)
- [Security reporting policy](SECURITY.md)

Product implementation and hardware deployment require a separate evidence-backed readiness decision. The authorization to create this repository is not product-release approval.


---

## Inherited repository engineering baseline (not product capabilities)

The sections below document the public GitHub Repository Bootstrap baseline retained in this destination. They describe repository creation, safe baseline maintenance, agent guidance, and repository operations—not RotatingAssetHealthMesh product features or implementation claims.

The public Bootstrap source supports GitHub's **Use this template** flow. This destination is not the Bootstrap source template. **Template enabled** refers to the public source repository's template setting; this destination is a consumer repository, not the source template.

## Shared public Agent Skills

The public Agent Skills architecture has been redesigned before first consumer adoption. The canonical 17-Skill library is in [.agents/skills/](.agents/skills/), with a [discovery catalog](.agents/skills/README.md), [host compatibility guide](docs/architecture/agent-skill-host-compatibility.md), and [architecture decision](docs/architecture/agent-skills-architecture-redesign.md).

This repository maintains 16 canonical public Agent Skills spanning GitHub operations, engineering standards/evidence, backlog management, data enablement, developer tooling, OCI acceptance, change governance, and repository engineering governance. The destination AGENTS.md points agents to the [public Skill catalog](.agents/skills/README.md), which defines conditional invocation and immutable snapshot selection. These files are versioned together at a full Bootstrap commit SHA and digest-checked as Bootstrap-managed paths; a consumer adopts a new snapshot only through an explicit, reviewed update PR.

The Skills define portable contracts; target repositories retain their own governance and stronger controls. Gateway-specific privileged-operation procedures remain owned by the [GitHub Agent Gateway](https://github.com/mojtaba-arvin/github-agent-gateway).

## Personal-first; Organization capabilities are optional

The standard baseline and target-local Task-v1 workflow support Personal-owned repositories; no Organization is required.



- **Personal account:** the baseline, governance, bootstrap scripts, and target-local Task-v1 workflow support Personal-owned repositories.
- **Organization account:** the same baseline works in an Organization. The standard Gateway path supports both Personal and Organization-owned destinations. Gateway verifies the initiating human's effective `admin` role, including inherited grants, before dispatching initialization.
- **No Organization dependency:** Bootstrap neither requires an Organization nor uses Organization Projects. Organization Projects v2 (GH-018) is a separate, optional Gateway capability; it is not installed or configured by this template.
- **Gateway orchestration:** Gateway authenticates the requester and dispatches initialization. The initializer runs on the destination repository's own Actions Runner.
- **No ownership coupling:** template owner, Gateway operator, and destination owner are independent.

For public-upstream Gateway operations, only verified public targets are eligible. Private targets must not send identifiers or operational data to a public Issue Inbox; use an appropriately private operator-controlled Gateway instance if central Gateway operations are needed.

### Trusted actor and fallback boundaries

The numeric GitHub user ID entries in `.github/agent-policy.json` authorize Task-v1 execution only; they do not restrict ordinary repository collaboration or PR merging.

The local initializer is an emergency/developer fallback only. It does not provide Gateway identity attestation and is not the normal initialization path.

## Adoption overview

Repositories that were not created from this template can adopt Bootstrap without being recreated. Adoption inventories the destination at an exact commit, produces a read-only plan, and proposes compatible Bootstrap capabilities plus a destination-specific manifest through one reviewable PR. Existing project-owned files and stronger governance are preserved; conflicts are reported rather than overwritten. After the adoption PR is merged, future Skills and baseline updates use the same pinned, PR-oriented template updater described below. Existing repositories can be retrofitted through the `bootstrap-adoption` Agent Skill using the authenticated GitHub integration; no destination clone or local GitHub CLI is required. See the [adoption architecture](docs/architecture/bootstrap-adoption-architecture.md) and [tracking epic #149](https://github.com/mojtaba-arvin/github-repository-bootstrap/issues/149). The shared Connector/Gateway execution contract is documented in [adoption-execution-contract.md](docs/architecture/adoption-execution-contract.md); Gateway repository installation is part of the same Bootstrap adoption PR; central App-backed API capabilities are still reported as unverified until their exact live acceptance passes.

## Run an adoption preview

From a Bootstrap checkout with GitHub CLI authenticated, run a read-only adoption preview against a pinned Bootstrap commit. The destination repository does not need to be cloned:

```bash
make template-adopt TARGET_REPOSITORY=OWNER/REPOSITORY SOURCE_SHA=FULL_40_CHARACTER_BOOTSTRAP_COMMIT_SHA
```

To create a reviewed adoption PR after inspecting a ready plan, add `APPLY=true`:

```bash
make template-adopt TARGET_REPOSITORY=OWNER/REPOSITORY SOURCE_SHA=FULL_40_CHARACTER_BOOTSTRAP_COMMIT_SHA APPLY=true
```

Preview requires read access. Applying requires destination Contents:write, Workflows:write, Issues:write, and Pull requests:write. The command uses the authenticated GitHub CLI identity and a Bootstrap checkout at the exact requested source SHA; the destination does not need to be cloned. It never writes to the default branch or changes settings/secrets. The standard-agent profile installs Bootstrap Skills, engineering policies, the Task-v1 read-only workflow, and the Gateway-owned installation bundle. The target-local template-update workflow is now a read-only deprecation shim; all agent-driven shared updates execute through Gateway. Bootstrap automatically loads the canonical Gateway Skill from the immutable Gateway repository/ref pinned in its own config and lock; users do not install Gateway or provide a second repository argument. The Gateway Skill itself is not copied into the destination. Gateway-owned files remain externally managed and cannot be overwritten by Bootstrap updates. Template-initialization-only workflows and owner administration scripts are explicitly excluded. For Personal-owned repositories, the authenticated owner can use the existing Task-v1 tasks through the job-local runtime authorization described above, without a persisted owner ID. Organization-owned repositories and non-owner actors remain fail-closed unless a trusted actor is explicitly enrolled through a reviewed change that updates the policy and manifest allowlists together. Existing schema-v2 adopters are routed to the existing update workflow; supported legacy manifests are routed to migration; unknown or conflicting states fail closed. See the [adoption architecture](docs/architecture/bootstrap-adoption-architecture.md).

## Manifest lifecycle and shared baseline updates

The manifest is versioned independently from the engineering policy. See [the v2 schema](bootstrap-manifest.schema.json), [the v1 migration schema](bootstrap-manifest-v1.schema.json), and [the observed snapshot schema](bootstrap-observed-state.schema.json).

Validate the current manifest with `python3 scripts/github-repository-bootstrap/manifest_state.py validate` or `make manifest-validate`. Legacy schema-v1 manifests can be migrated with `python3 scripts/github-repository-bootstrap/manifest_state.py migrate --manifest bootstrap-manifest.json` to preview the v2 result; add `--write` only after review.

`observe --repository OWNER/REPOSITORY` reads declared Bootstrap-managed paths through authenticated GitHub CLI at one resolved commit SHA. `audit` and `plan` are read-only and deterministic. The local `apply --target-root DIRECTORY --write` command remains a local create-only materializer; it never overwrites existing files or changes a remote repository.

### Propose a shared baseline update

**Preferred Agent path — Gateway-owned Preview/Apply.** Shared Bootstrap updates are executed by the configured central Gateway. The consumer does not dispatch a local workflow, does not mint a token, and does not use its `GITHUB_TOKEN` to create Issues, branches, commits, or PRs. The old `.github/workflows/template-update.yml` remains only as a read-only deprecation shim that fails with a migration message.

1. Verify the exact target is public before creating a request in a public Gateway Inbox; private targets require the operator's private Gateway.
2. Submit one Gateway Issue Inbox request using the immutable Bootstrap source SHA currently approved by GH-021:

```text
gateway-request:v1
{
  "schema_version": 1,
  "request_id": "agent-20261210-template-preview-0001",
  "operation": "bootstrap.adoption",
  "target": {
    "repository": "OWNER/REPOSITORY"
  },
  "params": {
    "contract_version": 1,
    "operation": "template_update_preview",
    "source_commit": "GATEWAY_APPROVED_FULL_BOOTSTRAP_SHA"
  }
}
```

3. Continue only when the Gateway result reports a READY, read-only Preview. Record its exact `destination_base_sha` and `plan_digest`; review the changed path set and ownership/conflict inventory. Preview must report `no_writes=true` and `writes_performed=false`.
4. Submit a separate Apply request with a new request ID, the exact Preview `destination_base_sha` and `plan_digest`, and a newly generated unique `idempotency_key` (8–128 safe characters):

```text
gateway-request:v1
{
  "schema_version": 1,
  "request_id": "agent-20261210-template-apply-0001",
  "operation": "bootstrap.adoption",
  "target": {
    "repository": "OWNER/REPOSITORY"
  },
  "params": {
    "contract_version": 1,
    "operation": "template_update_apply",
    "source_commit": "GATEWAY_APPROVED_FULL_BOOTSTRAP_SHA",
    "destination_base_sha": "EXACT_40_CHARACTER_SHA_FROM_PREVIEW",
    "plan_digest": "EXACT_SHA256_FROM_PREVIEW",
    "idempotency_key": "EXACT_IDEMPOTENCY_KEY_FROM_PREVIEW"
  }
}
```

For an existing-PR update, include the same exact `existing_pr` object in Preview and Apply: `pull_request_number`, `tracking_issue_number`, `head_branch`, and `head_sha`. The Preview plan digest and deterministic idempotency key bind this context. The Apply contract recomputes Preview and rejects a stale base, changed source, or digest mismatch before writing. Gateway returns the deterministic `idempotency_key` in Preview; Apply must use that exact value and must not generate or substitute a key. The protected Gateway workflow mints the exact target-scoped GitHub App Installation Token plus a separate read-only Gateway Child token from the same installation. New-PR Preview uses Contents:read only; existing-PR Preview also uses Issues:read and Pull requests:read. New-PR Apply uses Contents:write, Workflows:write, Issues:write, and Pull requests:write; existing-PR Apply uses Contents:write, Workflows:write, Issues:read, and Pull requests:read. The Gateway supplies a trusted actor commit identity; Bootstrap receives only the injected API client and identity data, never a private key, JWT, or token.

A successful Apply creates or reuses one tracking Issue, branch, and PR. The Apply transaction never writes the default branch, directly merges, or enables per-PR Auto-merge. After exact PR-head read-back, the calling agent may enable Auto-merge on that PR under the separate repository Auto-merge policy, with all required protections intact. A Gateway dispatch or Apply response by itself is not completion.

**Local maintainer fallback.** The Make target remains available only for an explicitly authorized maintainer/developer with a local Bootstrap checkout and an authenticated GitHub CLI identity with source read access plus **Contents: write, Workflows: write, Issues: write, and Pull requests: write** on the destination. It is not the normal agent route, and the destination repository does not need to be cloned:

```bash
make template-update \
  TARGET_REPOSITORY=OWNER/REPOSITORY \
  SOURCE_SHA=FULL_40_CHARACTER_BOOTSTRAP_COMMIT_SHA
```

Equivalent direct invocation:

```bash
python3 scripts/github-repository-bootstrap/template_update.py \
  --target-repository OWNER/REPOSITORY \
  --source-sha FULL_40_CHARACTER_BOOTSTRAP_COMMIT_SHA
```

Both local routes require the source SHA to resolve exactly and be an ancestor of the Bootstrap default branch. The destination must have a valid schema-v2 manifest and a component combination supported by the pinned compatibility matrix.

Update behavior is deliberately conservative:

- Only source paths explicitly marked `bootstrap-managed` are eligible. Destination `repository-owned` and `owner-managed` paths are skipped.
- A clean tracked file can be replaced; a missing managed file can be created.
- An existing untracked path is adopted only if its bytes already exactly match the source. Otherwise it is a conflict.
- A file whose current digest matches neither its recorded destination baseline nor the source digest blocks the entire update. No local edit is discarded.
- Removed source-managed paths are reported as conflicts; the updater does not delete files.
- The destination manifest's managed-file digests are advanced in the same proposed change.
- The updater rechecks the destination default-branch SHA, creates one issue-linked branch and PR, then reads back the exact PR head and verifies every proposed file digest and mode.
- Re-running reuses an existing PR only after verifying its source SHA, parent base SHA, branch ref, and file contents. An interrupted branch with the exact planned content can be resumed; a different branch is never overwritten.

A `BLOCKED` result creates no update branch or PR. A stale destination SHA requires a fresh Preview. The updater itself does not merge or enable Auto-merge; after a successful PR read-back, the calling agent may enable Auto-merge for that exact PR when the repository setting and required protections permit it. The updater does not change repository settings, secrets, collaborators, rulesets, or branch protection.

## Development and validation

Python 3.12+; the test suite uses the standard library only.

```bash
python3 -m unittest discover -s tests -v
python3 scripts/validate_component_compatibility.py
```

See [AGENTS.md](AGENTS.md), [CONTRIBUTING.md](CONTRIBUTING.md), [repository governance](docs/repository-governance.md), and [template maintenance architecture](docs/architecture/template-maintenance.md).

## Gateway installation and operation model

Bootstrap installs a **target-local, read-only task-v1** workflow for `inspect`, `test`, and `build`. This is not the central Gateway administration API and cannot delete branches/refs, manage rulesets, or perform other privileged GitHub operations.

Privileged operations use the operator-configured central GitHub Agent Gateway repository's Issue Inbox and its GitHub App. **A dedicated Gateway ChatGPT tool, MCP server, or connector is not required.** An agent submits and reads the request through ordinary authenticated GitHub Issue create/read operations in the configured Gateway repository; GitHub Actions and the Gateway App execute the registered privileged operation. A missing direct connector mutation is therefore a routing signal to Gateway, not a tooling blocker. The operator's App must be installed on each target repository with the minimum permissions required. App credentials stay in the Gateway repository and are never copied into targets.

The exact routing, visibility checks, request envelope, result verification, and GH-005 guarded ref-deletion procedure are documented in [Gateway operation routing](docs/gateway-operation-routing.md). Template adopters must configure their own Gateway locator and App installation; no upstream operator's Gateway instance is assumed.

## Pending Work and Auto-merge

The machine-maintained Pending Work index, relationship/activity states, refresh and recovery behavior, agent preflight, and consistency limits are defined in the canonical [Pending Work Recovery and Auto-merge Lifecycle](docs/architecture/pending-work-recovery.md).

Repository-level Auto-merge is an administrator-controlled GitHub setting; template creation, adoption, and file updates do not change it. The canonical lifecycle document defines the Gateway operation, administrator fallback, and per-PR requirements.
