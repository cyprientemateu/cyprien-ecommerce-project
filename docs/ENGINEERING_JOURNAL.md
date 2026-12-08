# 🛡️ Revive E-Commerce Platform — DevSecOps Rebuild Journal

## 🧭 Purpose

This document is the engineering journal for the rebuild of the Revive e-commerce platform's delivery pipeline. It records the project's evolution session by session across **both** repositories that make up the system:

- [`cyprien-ecommerce-project`](https://github.com/cyprientemateu/cyprien-ecommerce-project) (this repo) — application source + CI
- [`cyprien-ecommerce-project-automation`](https://github.com/cyprientemateu/cyprien-ecommerce-project-automation) — Helm chart + GitOps/CD

It tracks:

- why the rebuild was needed and what decisions were made, and why
- what was done each session, with real commands and real findings
- bugs found in the pre-existing pipeline, their root cause, and the fix
- capabilities gained at each stage
- lessons learned
- the roadmap toward full completion

This file is updated whenever a phase completes or a meaningful engineering decision is made.

---

# 📌 Project Summary

Revive is a microservices e-commerce app (fork of AWS's `retail-store-sample-app`) with six services — `ui`, `catalog`, `cart`, `orders`, `checkout`, `assets` — each with its own datastore. It was originally built during a DevOps training program on the program's shared infrastructure (self-hosted Jenkins, SonarQube, Slack). This rebuild moves the entire delivery pipeline onto personal resources and layers in a genuine DevSecOps posture, motivated by the maintainer's ongoing cybersecurity certification track — the goal is a pipeline that demonstrates security engineering judgment, not just a restored CI/CD pipeline.

**Decisions locked in before implementation began:**

| Decision | Choice | Why |
|---|---|---|
| CI platform | GitHub Actions | No self-hosted Jenkins server to maintain |
| CD target | Local Kubernetes (kind) + ArgoCD | No cloud spend required for a portfolio/learning deployment |
| Security depth | Full DevSecOps pass | SAST + SCA + image scanning + secrets scanning + SBOM + DAST, not a checkbox pass |
| Static analysis | SonarCloud | Free for public repos, replaces the training program's self-hosted SonarQube |

---

# SESSION 1 — 2026-09-04 — Discovery, Risk Assessment & Planning

## Objective
Before changing anything, understand exactly what the existing two-repo pipeline does, what's tied to the training program's shared infrastructure, and what a rebuilt, security-conscious version should look like.

## What I Did
- Read through both repositories end to end: every Jenkinsfile (6 total across both repos — 3 evolving variants in each), both `docker-compose.yml` files, the Helm chart in the automation repo, the vendored-but-unused per-service Helm charts, `sonar-project.properties`, and both READMEs.
- Identified every resource still pointing at the training program's infrastructure (self-hosted SonarQube host, one shared Docker Hub image reference, a shared Slack channel).
- Discovered the automation repo's `chart/templates/deploy.yaml` is not a real Helm template — it's a one-time hand-flattened dump of ~6 services' manifests, with only image-tag lines manually edited to look templated. Its own `_helpers.tpl` label helpers are defined but never actually used.
- Found two real base64-encoded Kubernetes `Secret` objects (`catalog-db`, `orders-db` passwords) committed directly to that file.
- Found a bug in the existing Jenkins pipeline: `mvn test -DskipTests=true` for the cart and orders services — meaning their unit tests had never actually been executed by CI, only compiled.
- Confirmed this repo's `checkout` service pinned its CI test image to `node:14`, which has been end-of-life since April 2023.

## Key Finding
The vendored `do-it-yourself/helm-chart/<service>/` directory already contains well-built, correctly parameterized per-service Helm charts (real templates, security contexts with `cap_drop: ALL` + `readOnlyRootFilesystem` + `runAsNonRoot`, resource limits) — but they're unused and still point at a stale third-party image (`prinsoo/revive-app`). This became the anchor decision for the CD rebuild: repoint and reuse these charts as umbrella-chart dependencies, rather than hand-writing new templates from scratch.

## Decisions Made
Decided on: GitHub Actions for CI, a local kind cluster + ArgoCD for CD, a full DevSecOps tooling pass, and SonarCloud for static analysis (see summary table above).

## Capabilities at this point
- **None changed yet** — this was a read-only discovery and planning session. Both repos still ran (in principle) on the old Jenkins pipelines, still had org-tied resources, and still had the two committed secrets.

## Lessons Learned
- A Helm chart directory with a valid `Chart.yaml` and `_helpers.tpl` is not proof the chart is actually templated — always check whether the templates reference the helpers, and whether a "template" file is actually static rendered output.
- `-DskipTests=true` flags in a CI pipeline are a red flag worth grepping for; a "passing" pipeline can be silently not testing anything.
- Before touching a legacy pipeline, map every hostname/credential/Slack channel/registry reference back to "whose infrastructure is this," not just "does it work."

---

# SESSION 2 — 2026-09-05 — Phase 0: Repository Recovery & Hygiene

## Objective
Fix a critical environment problem discovered while starting implementation, then clear out dead files from both repos before any pipeline changes land.

## What I Did

### The corruption
Both local repo copies lived under an OneDrive-synced folder (`OneDrive\Desktop\TCC-TEST\...`). Running `git status` in the automation repo failed outright:
```text
$ git log --oneline -3
fatal: bad object HEAD
```
Diagnosis showed `HEAD` → `refs/heads/main` → a commit hash with **no corresponding object** in `.git/objects` at all — the classic failure mode of OneDrive's file-locking/renaming interfering with git's content-addressed loose objects.

### The fix
```bash
mkdir -p C:/dev
cd C:/dev
git clone git@github.com:cyprientemateu/cyprien-ecommerce-project.git
git clone git@github.com:cyprientemateu/cyprien-ecommerce-project-automation.git

cd C:/dev/cyprien-ecommerce-project-automation
git fsck                 # clean
git log --oneline -3     # HEAD resolves correctly again
```
Before discarding the corrupted OneDrive copy, diffed it against the fresh clone to make sure no uncommitted work would be lost:
```bash
diff -rq "<OneDrive copy>" "C:/dev/cyprien-ecommerce-project-automation" --exclude=.git
# Only difference: validate.sh — a CRLF/LF line-ending difference, not a content change.
```
No work was lost. Both repos now live at `C:\dev\...`, outside any synced folder, eliminating the corruption risk going forward.

### Cleanup
Removed dead files that had no reference anywhere in either pipeline (verified by grepping all Jenkinsfiles/docs for each filename before deleting):

| Repo | File removed | What it was |
|---|---|---|
| app | `Jenkins Built-in environment Variables.yml` | Reference doc, irrelevant post-Jenkins |
| app | `do-it-yourself/helm-chart/check.yaml` | A pasted `helm install --dry-run` terminal output, not a real template |
| app | `do-it-yourself/src/checkout/a.sh` | Unrelated debug scratch script (`name=maryam` test snippet) |
| automation | `chart/a.sh` | One-line manual `yq` scratch command |
| automation | `chart/data.yaml` | Orphaned tag file, never referenced by any Jenkinsfile |

Both cleanups were committed and pushed as their own commits, kept separate from any functional pipeline change.

## Capabilities at this point
- Both repos are on a stable, corruption-free local git setup.
- Both working trees are free of dead scratch files and stale reference docs.
- No pipeline behavior has changed yet — Jenkinsfiles are still present and would still run as before if pointed at a Jenkins server.

## Lessons Learned
- Syncing a `.git` directory through OneDrive/Dropbox-style file sync is a known corruption risk — loose objects are immutable and content-addressed, and sync clients that rename/lock files mid-write can leave refs pointing at objects that never fully landed.
- Always diff a suspect working tree against a fresh clone before discarding it — don't assume "the remote has everything" without checking.
- Cleanup commits are worth keeping separate from functional changes; it keeps the diff of the "real" change reviewable.

---

# SESSION 3 — 2026-09-05 — Phase 1: GitHub Actions CI Migration

## Objective
Replace all three Jenkinsfiles in this repo with a single, consolidated GitHub Actions pipeline, fixing the known test-skipping bug along the way and laying in the first layer of DevSecOps tooling.

## What I Did
Authored `.github/workflows/ci.yml` consolidating `Jenkinsfile`, `Jenkinsfile3`, and `Jenkinsfile5` into one pipeline:

- **`secrets-scan`** (gitleaks) — gates every other job.
- **`test`** — matrix over `catalog(go) / ui(maven) / cart(maven) / orders(maven) / checkout(node)`. The `mvn test -DskipTests=true` bug from Session 1 is fixed — tests run for real now. `checkout`'s runtime bumped from `node:14` (EOL) to `node:20`.
- **`sast-sonarcloud`** + **`sast-semgrep`** — SonarCloud (`p/ci` default rules) plus Semgrep with `p/ci` + `p/owasp-top-ten` rulesets for security-specific patterns Sonar under-emphasizes.
- **`sca-dependency-review`** (PR-only, GitHub-native) + **`sca-per-language`** — `govulncheck` for catalog, OWASP Dependency-Check for the three Maven services, `npm audit --audit-level=high` for checkout.
- **`build-and-push`** — matrix over all 11 image variants (services + their `-db`/`-dynamodb`/`-rabbit-mq` companions), tagged with short git SHA (mirroring the one part of the old Jenkins pipelines that was already solid), `latest` on `main`, semver on `v*.*.*` tags. Each build immediately runs a **Trivy** scan (report-only for now — `exit-code: 0` — until the initial finding baseline is triaged), generates a **Syft** CycloneDX SBOM, and signs the image **keylessly with cosign**.
- **`trigger-cd-update`** — replaces the old Jenkins pattern of cloning the automation repo and running `yq`+`git push` directly from this repo's pipeline. Uses `repository_dispatch` instead, so this repo only needs a narrowly-scoped dispatch token rather than a token capable of pushing arbitrary commits to the other repo.
- **`validate-release-tag`** — inlines the same semver check `validate.sh` (in the automation repo) already does, run whenever the trigger is a `v*.*.*` tag push.

Also added `.github/workflows/codeql.yml` as a separate, lighter-weight scan (PR + weekly schedule) so CodeQL doesn't add latency to every push.

Updated `sonar-project.properties`: removed `sonar.host.url` (the training program's self-hosted SonarQube), added a `sonar.organization` placeholder for SonarCloud.

Deleted `Jenkinsfile`, `Jenkinsfile3`, `Jenkinsfile5` — fully superseded.

## Capabilities at this point
- A single, git-diffable CI definition exists, replacing three overlapping Jenkins pipelines.
- Every service's unit tests run for real (the skip-tests bug is fixed).
- Secrets scanning, two SAST tools, per-language SCA, container image scanning, SBOM generation, and image signing are all wired into the pipeline definition.
- **Not yet verified against a live run** — this workflow has not executed on GitHub yet. It needs four repo secrets configured first (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `SONAR_TOKEN`, `CD_REPO_DISPATCH_TOKEN`) and has not yet been committed/pushed.
- The automation repo has no receiving workflow yet for the `repository_dispatch` event this pipeline sends — that lands in Phase 5.

## Lessons Learned
- Folding Trivy + Syft + cosign into the same matrix leg as the build (rather than separate jobs that re-pull the image) avoids redundant image pulls and keeps per-image results co-located in one job's log.
- Introducing a hard-fail security gate (`exit-code: 1` on Trivy findings) on day one of a migration is likely to block on a backlog of pre-existing base-image CVEs unrelated to this change; starting in report-only mode and flipping to blocking once the baseline is triaged is a more realistic rollout.
- A `repository_dispatch` token scoped to just "trigger a workflow in repo X" has a much smaller blast radius than a token that can `git push` — worth the small extra plumbing of having the receiving repo own its own mutation logic.

---

# SESSION 4 — 2026-09-05 — First Live CI Run: SonarCloud Setup & Real Bugs Found

## Objective
Finish wiring `ci.yml` to a real SonarCloud project, push, trigger the first-ever live run of the migrated pipeline, and fix whatever it surfaces.

## What I Did

### SonarCloud project setup
Created the SonarCloud organization and project through its GitHub Actions-based wizard rather than "Automatic Analysis" (the two conflict — automatic analysis actively rejects a CI-driven scan). Corrected `sonar-project.properties` to the project's real assigned keys (`sonar.organization=cyprientemateu`, `sonar.projectKey=cyprientemateu_cyprien-ecommerce-project` — different from the placeholder guessed in Session 3). Also fixed a latent problem the wizard comparison surfaced: `sonar.java.binaries` pointed at a path with no compiled classes at all — added a Maven compile step ahead of the scan and pointed the property at each service's real `target/classes`.

### First live run — five real failures, all root-caused
Pushed and watched the first full run. Five jobs failed; none were flukes:

| Job | Root cause | Fix |
|---|---|---|
| `mvn test` (ui/cart/orders) | `mvnw` wrapper scripts were committed with mode `100644` (not executable) — an artifact of the repo's Windows-authored history | `git update-index --chmod=+x` on all three |
| `SCA (catalog)` — govulncheck | `go install govulncheck@latest` needs a modern Go toolchain; `setup-go` was matching `catalog/go.mod`'s declared `go 1.18`, too old to build it | Pinned `setup-go` to `1.23` for that step only (govulncheck still analyzes the older module fine) |
| `Unit tests (checkout)` | This fork ships **zero** `*.spec.ts` unit test files for checkout — only an e2e spec requiring a running app. Jest exits 1 on "no tests found" by default. Never caught before because the old Jenkins pipeline only ran `node --version`, never `npm test` | Added `--passWithNoTests`, documented as a known gap rather than silently faked |
| `SAST (Semgrep)` | Not a bug — the scan succeeded and found 36 real findings, then exited 1 because `--error` is designed to fail the build on findings | Switched to report-only (SARIF → GitHub code scanning tab), same rollout approach already used for Trivy; real findings triaged below |
| — (would have failed later) | `actions/dependency-review-action@v4` **does not exist** (only goes up to `v3`); `aquasecurity/trivy-action@0.24.0` was missing its `v` prefix (real tag: `v0.36.0`) | Both caught proactively while resolving action versions, before those jobs ever ran, and fixed |

### Supply-chain hardening, prompted by Semgrep's own findings
Semgrep's 36 findings included several categories:
- **5 "mutable action tag" findings** — every `uses: action@vN` reference in `ci.yml`/`codeql.yml` uses a floating tag. Fixed by pinning every action to its exact commit SHA (resolved via `git ls-remote --tags` against each action's repo), with the version kept as a trailing comment for readability.
- **2 "shell injection" findings** — `${{ github.ref }}` / `${{ github.ref_name }}` were interpolated directly into `run:` shell blocks. Fixed by routing them through `env:` first, per Semgrep's own recommended pattern.
- **3 findings in application source** (`cart`/`orders`/`ui` `application.yml`: Spring Boot Actuator fully exposed via `include: '*'`) and **1 in `do-it-yourself/src/load-generator/manifest.yml`** (missing `securityContext.allowPrivilegeEscalation: false`) — real, but application/config security posture decisions, not CI plumbing. Deliberately left alone rather than changed unilaterally; tracked below as a backlog item.

## Capabilities at this point
- `ci.yml` has now actually executed on GitHub, not just been authored
- Every previously-failing job has a root-caused fix, not a suppressed symptom
- SonarCloud project is real and correctly keyed
- Every GitHub Action reference across both workflow files is SHA-pinned
- Two genuine, previously-undetected latent bugs (`dependency-review-action@v4`, `trivy-action@0.24.0`) were caught and fixed *before* they ever executed
- Two real application-level security findings are now visible and tracked (Spring Actuator exposure, missing pod `securityContext` on the load generator) — not fixed yet, by design (see roadmap)

## Lessons Learned
- A workflow file that parses as valid YAML and "looks right" can still reference a non-existent action version or a mistyped tag — resolving every `uses:` line against the real upstream tag list (`git ls-remote --tags`) is worth doing once, not just trusting memory of common version numbers.
- `git ls-remote --tags` distinguishes annotated tags (which show a second `^{}` line with the real commit SHA) from lightweight tags (single line, already the commit) — pinning to the wrong one silently pins to a tag object instead of a commit.
- A repo's file-mode bits can be wrong for reasons that predate any of the current work (Windows-authored history, `core.filemode=false`) — `git ls-files -s <path>` is the fast way to check the actual tracked mode without trusting what's on disk.
- A security scanner correctly doing its job (Semgrep exiting 1 on real findings) looks identical in a CI failure list to a scanner that's broken — the fix isn't always "make it pass," sometimes it's "decide the right enforcement posture," which is a different question than "why did this fail."
- Catching a broken action reference before it ever runs (by resolving tags proactively) is strictly better than finding out when that job finally executes days/weeks later on some other trigger path (a git-tag push, in this case).

---

# SESSION 5 — 2026-09-05 — Second Live Run: Real Findings vs. Real Bugs

## Objective
Push the Session 4 fixes, watch the second live run, and separate "the pipeline is broken" from "the pipeline correctly found something real."

## What I Did

### Progress from Session 4's fixes
`checkout`, `ui`, `orders`, and `catalog` unit tests all passed this run — confirming the `mvnw` executable-bit fix and the `--passWithNoTests` fix both worked.

### `cart` unit tests — a second real bug
`DynamoDBCartServiceTests` (4 tests) failed with `SdkClientException: Unable to load AWS credentials from any provider in the chain`. Traced it to the actual code:
- `DynamoDBConfiguration.amazonDynamoDB()` only overrides the client's endpoint if `carts.dynamodb.endpoint` is set — otherwise it builds a client pointed at real AWS.
- The test's `application.properties` sets `aws.accessKeyId`/`aws.secretKey`, but those are **Spring properties in a test resource file**, not JVM system properties — the AWS SDK v1 credential chain only reads actual `System.getProperty("aws.accessKeyId")`/`aws.secretKey`, which Spring's environment never populates. The test's credential setup has never actually worked; it was masked by `-DskipTests=true` in the old Jenkins pipeline.
- This exactly mirrors what `docker-compose.yml` already does for local dev (`CARTS_DYNAMODB_ENDPOINT`, dummy `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`) — the pattern already exists in the project, it just was never wired into the test run.

**Fix**: added a conditional step (only for the `cart` matrix leg) that starts `amazon/dynamodb-local:1.20.0` via `docker run`, waits for it to accept connections, then runs `mvnw test` with `CARTS_DYNAMODB_ENDPOINT=http://localhost:8000` (env var, relaxed-bound to `carts.dynamodb.endpoint`) and `-Daws.accessKeyId=test -Daws.secretKey=test` (real JVM system properties this time, which Surefire forwards to the forked test JVM by default).

### Semgrep — a workflow bug, not a code bug
Semgrep's scan itself succeeded (0 exit) after Session 4's switch to `--sarif` output, but the **new** `upload-sarif` step failed: `Error: Resource not accessible by integration`. Root cause: uploading SARIF to GitHub's code scanning API requires the `security-events: write` permission, which this job didn't declare (GitHub's default `GITHUB_TOKEN` permissions don't include it). Fixed by adding an explicit `permissions:` block to the `sast-semgrep` job. Proactively added the same block — plus `id-token: write`, which keyless cosign signing needs for its Sigstore OIDC flow — to `build-and-push` too, since it has the same Trivy-upload-sarif step and hasn't run yet.

### `govulncheck` and `npm audit` — real findings, not bugs
Both tools now run successfully (the Go-toolchain fix from Session 4 worked) and both exit non-zero because they found **real, extensive, pre-existing vulnerabilities**: 39 findings from `govulncheck` (mostly Go standard-library CVEs only fixed in newer Go patch releases than this module's declared `go 1.18`), and 96 from `npm audit` (`10 low, 54 moderate, 26 high, 6 critical`, frozen dependency versions from the original 2022-era AWS sample fork). Applied the same report-only rollout already used for Trivy and Semgrep: `continue-on-error: true` on both steps, to be flipped to blocking once each baseline is triaged.

## Capabilities at this point
- Every previously-failing job now has a diagnosed, correct fix in place (pushed, not yet re-verified with a clean run)
- Three categories of "failure" are now clearly distinguished in the journal: infrastructure/config bugs (mvnw perms, wrong action refs, missing job permissions) vs. missing test setup (cart's DynamoDB dependency) vs. real, extensive pre-existing findings that need a separate triage effort (Go stdlib CVEs, npm audit backlog) rather than blocking this migration

## Lessons Learned
- A test class's credential setup can look complete (values are present in a properties file) while being silently wrong (wrong property namespace entirely) — always check *which* runtime actually reads the property, not just whether a property with a plausible name exists somewhere.
- Maven Surefire forwards the launching JVM's system properties to the forked test JVM by default (no explicit `<systemPropertyVariables>` needed) unless the project's POM overrides that — worth confirming per-project rather than assuming either way.
- `upload-sarif` and any GitHub code-scanning integration needs `security-events: write` explicitly declared per job; it is not part of the default `GITHUB_TOKEN` permission set.
- Cosign's keyless signing flow needs `id-token: write` for its Sigstore OIDC exchange — worth granting proactively before the job that needs it ever runs, rather than waiting to discover the gap live.
- Three different tools (Semgrep, govulncheck, npm audit) all needed the exact same policy decision on their first real run: report-only until the pre-existing finding baseline is triaged. Recognizing that as one repeated pattern, not three separate problems, kept the fixes consistent.

---

# SESSION 6 — 2026-09-06 — First Fully Green Run: Two Credential-Scope Bugs

## Objective
Resolve whatever remained from Session 5's push and get `ci.yml` to a genuine, fully green, end-to-end run.

## What I Did

### `build-and-push` — Docker Hub token scope
All 11 image builds failed identically at the push step:
```
failed to push .../a1cyprien_do_it_yourself_assets:8864787: failed to authorize:
failed to fetch oauth token: ... 401 Unauthorized: access token has insufficient scopes
```
Login succeeded (the base image pull worked fine), only the push was rejected — the signature of a Docker Hub access token created with **Read-only** scope rather than **Read & Write**. Fixed on Docker Hub's side by regenerating `DOCKERHUB_TOKEN` with write access. Not a workflow bug; a credential-provisioning gap from initial secret setup.

### `trigger-cd-update` — wrong PAT permission (my error)
`repository_dispatch` failed: `Error: Resource not accessible by personal access token`. Root cause: I originally created the `CD_REPO_DISPATCH_TOKEN` with `Actions: Read and write` — but the `POST /repos/{owner}/{repo}/dispatches` endpoint actually requires **Contents: Read and write** on a fine-grained PAT. `Actions` permission covers workflow-run operations (re-run, cancel, read logs), not triggering dispatch events. Fixed by editing the token's permissions on GitHub (repository access stayed scoped to just the automation repo; only the permission changed, not the token string).

### `SCA (dependency review, PRs only)` — skip, not a bug
This job shows as skipped by design: `if: github.event_name == 'pull_request'` — the GitHub `dependency-review-action` diffs a PR's dependency changes against its base branch, which only makes sense on an actual pull request, not a direct push to `main`. It will run for real on the next PR opened against `main`.

## Result
**First fully green run, end to end**: secrets scan → all 5 services' unit tests → both SAST tools → all SCA jobs (report-only ones included) → all 11 image builds, scans, SBOMs, and signings → the `repository_dispatch` notification to the automation repo. Phase 1 (GitHub Actions CI migration) is complete and verified, not just authored.

## Lessons Learned
- Docker Hub access tokens are scoped at creation (Read-only / Read & Write / Read-Write-Delete) — a token that successfully authenticates can still be rejected on `push` specifically if scoped read-only. The "401 insufficient scopes" error text is the tell, distinct from a plain "unauthorized" login failure.
- GitHub fine-grained PAT permission names don't always map intuitively to REST API operations — `repository_dispatch` sits under **Contents**, not **Actions**. I originally created the token with `Actions: Read and write`, but the dispatches endpoint requires `Contents: Read and write`. When granting a PAT for a specific API call, check that endpoint's documented required permission directly rather than guessing from the feature area it seems to belong to — worth remembering for the next token this project needs.
- A job showing "Skipped" in the Actions UI isn't inherently a signal something's wrong — check the job's `if:` condition against what actually triggered the run before assuming it's broken.

## 📸 Evidence
- [SonarCloud dashboard — first analysis, quality metrics computed](../images/screenshots/s6-sonarcloud-dashboard.png)
- [Docker Hub — all 11 image repositories pushed successfully](../images/screenshots/s6-dockerhub-repositories.png)

---

# SESSION 7 — 2026-09-20 — Phase 3: kind + ArgoCD, and Making the Chart Actually Work

## Objective
Stand up a local Kubernetes cluster and ArgoCD, turn the automation repo's broken `deploy.yaml` into a real umbrella chart, and get the app genuinely running from personal images under ArgoCD's management — not just rendering, actually running.

## What I Did

### Environment check before starting
Confirmed `kind` was installed (in the `Ubuntu-24.04` WSL distro, from a prior session) but no cluster existed. Installed `helm` there too — the official install script's `sudo cp` step hung indefinitely (no TTY for a password prompt in a non-interactive WSL invocation); switched to a user-local install (`~/.local/bin/helm`, no root needed) instead.

### An 11-month-old forgotten kind cluster was starving WSL2 of memory
`kind create cluster --name revive` succeeded, but the resulting `revive-control-plane` container immediately went into a crash/restart loop, and ArgoCD's install (also done this session, via `kubectl apply --server-side` — plain `apply` failed on one CRD exceeding etcd's 256KB last-applied-configuration annotation limit) landed on top of an already-strained VM. Root cause: a second, completely unrelated `kind-control-plane` container had been running for **11 months**, invisible in an earlier session's check (Docker Desktop's WSL2 backend likely hadn't finished syncing state that time). Two Kubernetes control planes in a WSL2 VM capped at 5.8GB total memory left neither one stable. Confirmed the old cluster was unused, then deleted it — freed ~1GB, and the crash loop stopped immediately.

### Repointed and vendored the per-service charts
Repointed all 6 app-service charts under `do-it-yourself/helm-chart/` (this repo) from the stale `prinsoo/revive-app` to the real `cyprientemateu/a1cyprien_do_it_yourself_<service>` images. Then, in the automation repo, copied all 11 per-service chart directories (6 app + 5 datastore: mariadb, dynamodb-local, redis, postgresql, rabbitmq — the postgresql one was later replaced with a second MariaDB copy, see Session 8) verbatim into `chart/charts/` as plain vendored subdirectories — Helm auto-discovers any chart under `charts/`, no `dependencies:` block or `helm dependency update` network resolution needed, so a bare `git clone` of the automation repo alone is enough to render or install it. Deleted the old hand-flattened `templates/deploy.yaml` and its unused `_helpers.tpl`, and collapsed four old values files down to `values.yaml` + `values-dev.yaml` + `values-production.yaml`.

### The datastore subcharts were already correctly pre-wired — good news I almost second-guessed
Expected to need to hand-wire hostnames between the app charts and the Bitnami-based datastore subcharts (e.g. catalog → its MariaDB). Checked instead of assuming, and found the original chart author had already done this: catalog's Go binary defaults `DB_ENDPOINT` to `catalog-db:3306` in code, and the mariadb subchart's `primary.service.name` value is already hardcoded to `"catalog-db"` — same exact-match pattern for orders-db (`orders-db`; **correction, Session 8: this was a PostgreSQL chart, which turned out to be the wrong database for the `orders` image — see Session 8**), checkout-db/redis (`checkout-redis`, via `master.service.name`, independent of replication architecture), and carts-db/dynamodb-local (`carts-db`, via a direct `app_name` value). Confirmed via `helm template` + a small script parsing the rendered Service objects rather than trusting my own reading of nested Bitnami values files. The one real gap: rabbitmq's default `auth.username` ("orders_user") doesn't match what the orders Spring app actually connects as (Spring's own default, `guest`/`guest`, since orders sets no override) — fixed with a values override rather than templating changes.

### Bitnami pulled the exact image tags these charts pin
First real deploy attempt: `mariadb`, `postgresql`, `redis`, and `rabbitmq` all failed with `ImagePullBackOff` — `docker.io/bitnami/mariadb:11.2.2-debian-11-r6: not found`. This is Broadcom's 2025 change to Bitnami's free container images: older/specific tags were pulled from the public `bitnami/*` Docker Hub namespace. A community-run `bitnamilegacy/*` archive exists, but only kept newer snapshots than what these charts originally pinned — queried Docker Hub's API directly for what's actually available and repointed all four to the closest current tag (`mariadb:11.8.3`, `postgresql:17.6.0`, `redis:8.2.1`, `rabbitmq:4.1.3`) rather than guessing. (The PostgreSQL repoint became moot in Session 8, when that chart was replaced.)

### The HPA default was silently overriding `replicaCount`
Set `replicaCount: 1` in `values-dev.yaml` for every app service to keep this light on a laptop-hosted kind cluster — `catalog` obeyed it, the other five didn't, still coming up with 3 replicas each. Root cause: those five default `autoscaling.enabled: true` with `minReplicas: 3` (`catalog` is the one exception, already `false`), and the Deployment template omits the `replicas:` field entirely whenever autoscaling is enabled, handing control to the HPA instead — which kind has no `metrics-server` for anyway, so it was just stuck at its floor. Disabled autoscaling in the dev overlay rather than leaving it non-functional.

### Two JVM services got OOMKilled at the charts' default memory limit
After the image and replica fixes, `carts` and `orders` kept crash-looping — but with climbing restart counts even *after* their dependencies had been stable for several minutes, unlike the transient dependency-not-ready restarts everything else settled out of. `kubectl describe pod` showed the real reason directly: `Last State: Terminated, Reason: OOMKilled, Exit Code: 137`. Both charts default to a 256Mi memory limit, too tight for a Spring Boot JVM carrying the OpenTelemetry javaagent. Bumped both to 512Mi in the dev overlay (matching `ui`'s chart, which already used 512Mi and had stayed stable throughout).

### First successful manual deploy, then handed off to ArgoCD properly
`helm install` into a `revive-dev` namespace eventually reached all 11 pods `1/1 Running`, and `curl` through a port-forward to the `ui` service returned a real 200 with the rendered storefront HTML (13241 bytes) — full `ui → catalog → mariadb` connectivity confirmed, not just pods being up. Rather than leave that manual release in place, uninstalled it, committed and pushed the corrected chart plus two new `argocd/application-{dev,production}.yaml` manifests (dev: automated sync + self-heal; production: no `automated:` block, a deliberate human-approval gate, not yet wired to a real release tag), then applied the dev Application directly. ArgoCD synced it from GitHub — not from local files — straight to `Synced` / `Healthy`, and the same `curl` test against the ArgoCD-managed `ui` service returned the identical 13241-byte response.

## Capabilities at this point
- A local kind cluster (`revive`) and ArgoCD are running, both confirmed stable after resolving the memory contention
- The automation repo's chart is a real, working umbrella chart — `deploy.yaml` and its two committed secrets are gone
- All 11 services deploy successfully from personal Docker Hub images (**correction, Session 8: "fully wired to their datastores" was overstated — `orders` was crash-looping against a database its image cannot talk to, and I only verified `ui → catalog → mariadb`**)
- ArgoCD manages the dev environment declaratively, synced from the actual GitHub repo, auto-syncing with self-heal
- A production Application exists but requires manual sync and isn't yet tracking a real release artifact

## Lessons Learned
- Before diagnosing a "why won't this container stay up" problem as a config issue, check for resource contention from something *unrelated* first — `docker ps -a` and `free -h` are cheap, and in this case the real fix was deleting an 11-month-old cluster, not anything in the chart.
- A prior session's "nothing here" finding can be wrong if the check ran before a subsystem (here, Docker Desktop's WSL2 backend) had fully synced state — don't treat an old negative result as permanent truth without a quick re-check when circumstances changed.
- `sudo` inside a non-interactive script invocation just hangs forever waiting for a password that will never come — prefer a user-local install path when one exists rather than fighting root access for a local dev tool.
- Don't assume a vendored chart needs hand-wiring between services — render it and check what it actually produces first. These charts turned out to already be correctly wired for four of five integration points; only one (rabbitmq auth) was a real gap.
- Public availability of specific container image tags isn't permanent, even for a major, widely-used vendor's images — a chart written a year or two ago can reference a tag that simply no longer resolves. Query the registry directly for what's currently available rather than assuming the original pin still works.
- A values override can be silently ineffective if something else (here, an HPA) controls the same field through a different path — check the actual rendered/live object, not just that the override was accepted without error.
- `OOMKilled` (exit code 137) and a generic crash loop look identical in `kubectl get pods` output; `kubectl describe pod`'s `Last State` block distinguishes them immediately and should be the first thing checked, not the last.

## 📸 Evidence
- [The storefront actually rendering — `ui → catalog → mariadb` confirmed end to end](../images/screenshots/s7-app-storefront.png)
- [ArgoCD Applications list — `revive-dev`, Healthy/Synced](../images/screenshots/s7-argocd-applications-list.png)
- Full resource tree, scrolled through (ConfigMaps → Secrets → Services → Deployments/Pods → StatefulSets → NetworkPolicies/PDBs → RBAC):
  [1](../images/screenshots/s7-argocd-tree-1-configmaps.png) · [2](../images/screenshots/s7-argocd-tree-2-secrets.png) · [3](../images/screenshots/s7-argocd-tree-3-services-a.png) · [4](../images/screenshots/s7-argocd-tree-4-services-b.png) · [5](../images/screenshots/s7-argocd-tree-5-deployments-pods.png) · [6](../images/screenshots/s7-argocd-tree-6-deployments-statefulsets.png) · [7](../images/screenshots/s7-argocd-tree-7-statefulsets.png) · [8](../images/screenshots/s7-argocd-tree-8-networkpolicies-pdbs.png) · [9](../images/screenshots/s7-argocd-tree-9-poddisruptionbudgets-rbac.png)
  - Shot 5 caught `orders` live in `crashloopbackoff` mid-sync — direct visual corroboration of the OOMKilled issue described above, not staged after the fact.

---

# SESSION 8 — 2026-11-05 — Manual Rebuild: `orders` Was Never Actually Healthy

## Objective
Rebuild the cluster and deploy by hand, command by command, to re-learn Kubernetes instead of relying on ArgoCD to hide the mechanics. Not a planned debugging session — it turned up a real bug that Session 7 had missed.

## What I Did

### A `1/1 Running` pod that wasn't healthy
After `helm install` into a fresh `revive-dev` namespace, `orders` kept restarting. The Session 7 ladder worked, in order:
1. `kubectl describe pod` → `Last State: Terminated`, `Reason: Error`, `Exit Code: 1` — not `OOMKilled`, so not the Session 7 memory problem.
2. `kubectl logs --previous` → the last `Caused by:` line said no suitable JDBC driver was found for `jdbc:postgresql://orders-db:5432/orders`.

### Root cause: the chart didn't match the app
The `orders` image (upstream `retail-store-sample-orders:0.2.0`) ships only the MariaDB JDBC driver. `pom.xml` lists only `org.mariadb.jdbc:mariadb-java-client`, and `docker-compose.yml` runs it with the `mysql` profile against MariaDB. The Helm chart I inherited pointed it at PostgreSQL. It could never have worked. My first hypothesis — CPU starvation — was wrong; I had guessed before reading the log.

### Fix
Replaced the PostgreSQL `orders-db` chart with a second copy of the MariaDB chart, in both repos so they cannot drift:
- Chart renamed to `orders-mariadb` so its resource names and its values key do not collide with `catalog-db`'s `mariadb` (Bitnami charts derive names from release + chart name). Its Service is still named `orders-db`, which the app expects.
- `orders` ConfigMap: profile `mysql,rabbitmq`, separate `SPRING_DATASOURCE_WRITER_*` / `_READER_*` URLs (`jdbc:mariadb://orders-db:3306/orders`) — the app has two persistence units, `writer` and `reader`.
- `orders` Secret: matching `WRITER`/`READER` username and password keys.
- Umbrella `values.yaml`: dropped the `postgresql:` block, added an `orders-mariadb:` image repoint to `bitnamilegacy/mariadb:11.8.3`.

### Verification — done properly this time
- Rendered with `helm template` first: no PostgreSQL left, both MariaDB StatefulSets and Services present.
- Live: `Started OrdersApplication in 184.691 seconds`, with `HikariPool-1` and `HikariPool-2` (writer and reader) both `Start completed`, and **0 restarts** after nearly 4 minutes.
- `GET /actuator/health` → `{"status":"UP"}`; `GET /orders` → `[]` (a real read through the database).

## Capabilities at this point
- `orders` runs healthy on MariaDB; the chart in both repos now matches what the image actually supports
- All 11 services have now actually been verified running, not just scheduled

## Lessons Learned
- **`1/1 Running` is not health.** None of the app charts define readiness probes, so Kubernetes reports a pod ready the moment its container starts — here, for the full 3 minutes the JVM was still booting, and for as long as it was crash-looping between restarts. Verify with the real endpoint (`/actuator/health`), not the pod list.
- **Verify over a long enough window.** Crash-loop backoff reaches 5 minutes, so a 30-second look can miss a failure entirely. The old crash came about 95 seconds into startup; the check that mattered was after that point.
- **Read the log before forming a theory.** I guessed CPU starvation; the log said "no suitable driver" in one line.
- **My Session 7 claim that all 11 services were "fully wired" was wrong.** I had verified one path (`ui → catalog → mariadb`) and generalized it. State what was actually tested.
- **A ConfigMap or Secret change does not restart pods.** There is no checksum annotation on the Deployments, so after `helm upgrade` the running pods kept the old config until `kubectl rollout restart`. Chart-level fix is on the roadmap.
- **Check that a chart matches the app, not just that it renders.** The PostgreSQL chart rendered and deployed cleanly. Only the application's own dependency list (`pom.xml`) showed it was wrong.
- A 100m CPU limit makes the JVM start in about 3 minutes. Fine for a demo cluster; it is also exactly the situation readiness probes exist for.

## 📸 Evidence
- [A completed checkout in the browser — order confirmation page, personal email redacted](../images/screenshots/s8-checkout-order-confirmation.png) — the order number shown here (`20392d6c-…-b9419ba80e09`) was then found via `GET /orders`, so the request went `ui → checkout → orders → orders-db` and was persisted, not just acknowledged. The stored order has no line items; that is how the upstream checkout service builds the order (see below), not a deployment fault.

## Other observations (not fixed yet)
- **The stored order has no line items and the name `John Doe` — traced to the app, not the deployment.** Querying the database directly showed `CUSTOMER_ORDER` with one row and `CUSTOMER_ORDER_ITEM` empty, so `GET /orders` was not hiding anything. The cause is in the upstream checkout service: `src/checkout/src/checkout/orders/HttpOrdersService.ts` hardcodes `firstName: "John"`, `lastName: "Doe"` and `items: []`, and only the email comes from the real request. The sample app never forwards the cart contents to `orders`. This is inherited upstream behaviour and not something the chart can fix; the `carts` leg of checkout is therefore still unexercised end to end. (Hibernate also created the `CUSTOMER_ORDER` / `CUSTOMER_ORDER_ITEM` schema on its own against the empty MariaDB, so no init script is needed.)
- `MultiplePodDisruptionBudgets` warning: the charts ship overlapping PDBs for the same pods.
- `pullPolicy: Always` combined with the `:latest` tag means pods are not reproducible between restarts.
- The datastores have no PersistentVolumeClaims on this cluster, so data does not survive a pod restart (acceptable for a demo, worth stating).

---

# SESSION 9 — 2026-11-06 — Manual Rebuild, Part 2: ArgoCD From Scratch, and Proving GitOps Both Ways

## Objective
Finish the manual rebuild started in Session 8, this time with ArgoCD included: install it by hand, let it deploy the chart from GitHub, and then actually test what GitOps promises instead of just watching a green status — both directions (Git → cluster, and cluster drift → reverted).

## What I Did

### Bringing the cluster back
`docker start revive-control-plane` restored the stopped kind node (`Ready`, v1.32.0). Every system pod showed one restart, which is normal after a stop/start. The previous day's Helm release had been uninstalled, so `revive-dev` was an empty namespace — a precondition, because ArgoCD cannot adopt a namespace that already holds a Helm-managed release.

### Installing ArgoCD by hand
Created an `argocd` namespace and applied the official manifest with `kubectl apply --server-side --force-conflicts` (plain `apply` fails on the `applicationsets` CRD with `metadata.annotations: Too long`, the same issue as Session 7). The install created CRDs, RBAC, ConfigMaps, Services, six Deployments and a StatefulSet, plus ArgoCD's own NetworkPolicies. At about 86 seconds three pods were still `PodInitializing` (image pulls); by 5 minutes all 7 were `1/1 Running` with 0 restarts. I retrieved the generated admin password from the `argocd-initial-admin-secret` Secret — a reminder that a Kubernetes Secret is base64-encoded, not encrypted — and reached the UI (v3.6.1) through a port-forward.

### Applying the Application
Before applying `argocd/application-dev.yaml` I worked out what each block means. `source` is the Git repo, branch and chart path plus the values files; `destination` is the target cluster and namespace (`https://kubernetes.default.svc` means "the cluster ArgoCD itself runs in"); `syncPolicy.automated` is about whether a human must approve a sync — `prune` deletes cluster resources removed from Git, `selfHeal` reverts manual drift back to what Git says. ArgoCD then deployed from GitHub, not from local files: `Synced` to `main (f7dcfec)`, 63 resources `Synced`, 47 `Healthy`, with the MariaDB `orders` chart from Session 8 — which is why that fix had to be pushed before this step.

### Verified properly this time
All 11 pods read `1/1` after 56 seconds, which cannot be true of JVM services that need about 3 minutes — the same blind spot as Session 8. So I did not stop at ArgoCD's `Healthy`:
- `orders` returned `{"status":"UP","groups":["liveness","readiness"]}` on `/actuator/health`.
- At 7 minutes every pod had 0 restarts except `catalog` at 3, and that count had stopped climbing (most likely it started before its MariaDB was accepting connections and retried; I did not inspect its logs).

### What ArgoCD does, and what Kubernetes does
I tested the difference by hand:
- **Deleting a pod** (`ui` via `kubectl`, `carts` through the UI): the ReplicaSet created a replacement within seconds. That is Kubernetes' own controller loop — it works whether or not ArgoCD exists. While the replacement `carts` JVM booted, ArgoCD showed the app as `Progressing`, then `Healthy`.
- **Scaling the `ui` Deployment to 3 by hand**: reverted to 1 within seconds. With a watch running, `READY` went `1/1 → 1/3`, `UP-TO-DATE 3`, then back to `1/1` and `UP-TO-DATE 1`, and the extra pods never became available. `status.operationState.operation.initiatedBy` was `{"automated":true}` — ArgoCD started that sync itself. This is `selfHeal`, and it only applies when the Deployment's *declared spec* drifts from Git; a pod is owned by a ReplicaSet and is Kubernetes' job.
- One small trap: my first scale commands failed with `deployment "revive-ui" not found`. Resource names derive from the Helm release name, which under ArgoCD is the Application name (`revive-dev`), so the Deployment is `revive-dev-ui`. Session 8's manual release was named `revive`.

### The GitOps loop, Git → cluster
I changed `ui`'s `replicaCount` from 1 to 2 in `chart/values-dev.yaml`, committed (`477de55`) and pushed. ArgoCD picked it up and showed `Synced` to `477de55` with two `ui` pods. I then reverted it to 1 (`e435126`) and watched ArgoCD scale back down — no `kubectl` change was made for either rollout. ArgoCD has no webhook from GitHub here, so it finds out by polling (about every 3 minutes) unless you click Refresh or annotate the Application. I was impatient and checked before the poll; it caught up on its own.

### Two environment problems that cost time
- **`git push` from WSL failed with `Permission denied (publickey)`.** The remote is SSH and WSL had no key GitHub knew about; earlier pushes had run from the Windows side. I generated a separate `ed25519` key in WSL, loaded it into `ssh-agent`, pointed `~/.ssh/config` at it, added only the `.pub` half to GitHub, and confirmed with `ssh -T git@github.com` before pushing the revert from WSL. (The first connection also prompted to trust GitHub's host key — worth checking that fingerprint against GitHub's published one rather than answering `yes` blindly.)
- **`git diff` in WSL showed every file as changed, with `^M` on each line.** The files were stored with LF but checked out as CRLF by Windows Git (`core.autocrlf=true`), and WSL Git had no such setting. Nothing was actually modified — Windows Git showed a clean tree apart from the one real edit — but a `git add -A` from WSL would have committed whole-file whitespace changes. Interim fix: `git config core.autocrlf true` in that repo. Permanent fix: a `.gitattributes` in both repos (below).

### `.gitattributes` in both repos
Both indexes were already pure LF (0 CRLF files), so the rules enforce what is already true: `* text=auto eol=lf`, `*.sh` forced to LF (CRLF breaks a shebang line), `*.cmd`/`*.bat` forced to CRLF (the app repo's `mvnw.cmd` needs it on Windows), and common binary types marked `binary`. Before committing I ran `git add --renormalize .` for real, listed what it changed in the index (nothing outside the new file), and reset — so the change is provably a no-op on existing content.

## Capabilities at this point
- ArgoCD installed by hand and managing `revive-dev` from GitHub, with 11 services running
- GitOps proven in both directions: a Git commit changes the cluster, and a manual cluster change is reverted
- The difference between ArgoCD's `selfHeal` and Kubernetes' own ReplicaSet repair is demonstrated, not just read about
- Git works from both Windows and WSL on the same checkouts, with line endings enforced by the repository itself

## Lessons Learned
- **ArgoCD `Healthy` inherits the weakness of the pod's readiness signal.** With no readiness probes it can report green while a JVM is still booting. Verify with the application's own endpoint, and over a window longer than startup.
- **Know which layer is doing the repairing.** Pod deleted → ReplicaSet (Kubernetes). Deployment spec edited by hand → ArgoCD `selfHeal`. Mixing those up makes both harder to debug.
- **Resource names depend on the Helm release name**, which ArgoCD sets from the Application name. A command copied from a manual `helm install revive` run does not match an ArgoCD-managed `revive-dev`.
- **A polling-based GitOps tool is not instant.** Without a webhook, expect up to about 3 minutes, and know how to force a refresh.
- **"Whole file changed" in a diff is often only line endings.** Check `git ls-files --eol` (index vs working tree) before believing it, and never `git add -A` until you know which kind of change you are looking at.
- **When two tools share one working tree, put the rule in the repo, not in each machine's config.** `.gitattributes` travels with the repository; `core.autocrlf` does not.
- **Test a rule before committing it.** `git add --renormalize .`, inspect, `git reset` shows exactly what a `.gitattributes` would rewrite.
- A personal email appeared in ArgoCD's commit-author display and in screenshots. Redact before publishing — and note the same address is in the metadata of every public commit (GitHub's `@users.noreply.github.com` address avoids that for future commits).

## 📸 Evidence
Bringing it up:
- [Cluster restarted, node `Ready`, `argocd` namespace created](../images/screenshots/s9-01-cluster-restart-argocd-namespace.png)
- ArgoCD install, `--server-side` apply output: [1](../images/screenshots/s9-02a-argocd-install-server-side-apply.png) · [2](../images/screenshots/s9-02b-argocd-install-server-side-apply-networkpolicies.png)
- [ArgoCD pods still initializing at ~86s](../images/screenshots/s9-03-argocd-pods-initializing.png) → [all 7 `1/1 Running`, 0 restarts](../images/screenshots/s9-04-argocd-pods-running.png)
- [Port-forward to the ArgoCD UI](../images/screenshots/s9-05-argocd-ui-port-forward.png)

Deploying and verifying:
- [Application applied; pods starting, `catalog` at 3 restarts early on](../images/screenshots/s9-06-application-applied-pods-starting.png)
- [`revive-dev` `Synced` + `Healthy` to `f7dcfec` — resource tree (author email redacted)](../images/screenshots/s9-07-argocd-revive-dev-synced-healthy.png)
- [Applications list: `Healthy` / `Synced`](../images/screenshots/s9-08-argocd-applications-list-healthy-synced.png)
- [`orders` `/actuator/health` → `UP`](../images/screenshots/s9-09-orders-actuator-health-up.png)
- [`Synced`/`Healthy` and all pods stable at 7 minutes](../images/screenshots/s9-10-argocd-app-synced-pods-stable.png)

What heals what:
- [A deleted `ui` pod replaced by its ReplicaSet](../images/screenshots/s9-11-pod-deleted-replicaset-recreates.png)
- [Manual scale reverted by ArgoCD (including the wrong-name `revive-ui` attempt)](../images/screenshots/s9-12-selfheal-scale-reverted-terminal.png)
- [ArgoCD `Progressing` while a replacement `carts` pod boots (author email redacted)](../images/screenshots/s9-13-argocd-progressing-carts-pod-replaced.png)
- [Watching `READY` go 1/1 → 1/3 → 1/1; `initiatedBy: {"automated":true}`](../images/screenshots/s9-14-selfheal-scale-watch-automated-sync.png)

GitOps, Git → cluster:
- [`Synced` to `477de55` "run 2 ui replicas" — two `ui` pods (author email redacted)](../images/screenshots/s9-15-gitops-two-ui-replicas-synced.png)
- [`Synced` to `e435126` "back to 1 ui replica" — one `ui` pod (author email redacted)](../images/screenshots/s9-16-gitops-back-to-one-ui-replica-synced.png)

---

# SESSION 10 — 2026-12-08 — The Pipeline Had Been Red for a Month

## Objective
A GitHub email reported a failed CodeQL run. I set out to find out why — and found that it was the smallest of the problems.

## What I Did

### What was actually broken
| Failure | Cause | Since |
|---|---|---|
| CodeQL `java-kotlin` | `autobuild` looks for a build file at the repo root; the three Maven projects are under `do-it-yourself/src/` | **Every run since 2026-09-07 (14 of 14)** — Java had never been analyzed by CodeQL |
| CI `Unit tests (cart)` | Testcontainers 1.17.6 speaks Docker API 1.32; GitHub's runners now require at least 1.40 | 2026-11-05 (last green: 2026-10-04) |
| CI secrets scan (manual run) | A manual run scans the whole history and reported 9 findings; push runs only scan the new commits | Seen on 2026-12-01 |

Because `build-and-push` depends on the tests, the failing `cart` test also meant SonarCloud, all image builds and the CD notification had been **skipped** for a month. I had assumed my 11-05 and 11-06 pushes were green and never opened the Actions tab.

### Fixes
- **CodeQL:** `build-mode: manual` for Java, compiling `ui`, `cart` and `orders` with JDK 17; added a `push` trigger on `main`; upgraded to CodeQL Action v4.39.5, pinned by commit SHA.
- **`cart`:** Testcontainers 1.17.6 → 1.21.4.
- **Secrets findings:** reviewed each one before ignoring anything. Six were `sonar.projectKey` (a public identifier) and one a truncated example key in the upstream RabbitMQ chart README — false positives. Two were Kubernetes `Secret` objects holding the demo database password — a real detection of a known, accepted gap, not a false positive. Added `.gitleaksignore` listing exactly those nine fingerprints, with the reason for each, so anything new is still reported. No credential needed rotating.

### Fixing one failure uncovered the next two
With the tests passing, SonarCloud ran for the first time in two months and failed with `403`. SonarCloud removes tokens that have no expiration date after 60 days of inactivity, and mine had last been used on 10-04 — idle because the broken tests stopped the pipeline before it reached SonarCloud. After a new token, everything passed up to the very last step, where the CD notification failed with `Bad credentials`: `CD_REPO_DISPATCH_TOKEN` was no longer valid either (most likely expired). I replaced it with a fine-grained token limited to the automation repo with `Contents: Read and write`.

### Verification
- CodeQL: Go, Java and JavaScript/TypeScript all succeeded.
- Manual CI run: `.gitleaksignore` picked up, **144 commits scanned, no leaks found**; unit tests for all five services passed; SonarCloud passed; all 11 images built and pushed.
- Re-running the single failed job after replacing the dispatch token: `Notify automation repo` succeeded — the whole pipeline green again.

### What SonarCloud reports
The quality gate shows **Passed**, which is not the same as clean: Security **D (46 issues)**, Reliability **C (108)**, Maintainability **A (320)**, hotspots 100% reviewed, duplications 8.6%, and **coverage 0.0%**. Coverage is zero because no job or `pom.xml` produces a coverage report for Sonar to read — it was never measured. These findings are not triaged yet.

## Capabilities at this point
- CI green end to end again, including image publication and the CD notification
- CodeQL analyzes all three language groups on push, PR and weekly
- A full-history secrets scan passes, with every ignored finding documented

## Lessons Learned
- **A push is not done until its pipeline is.** I treated "pushed" as "passed" twice. Check the run, or turn on failure notifications and read them.
- **A failing early job hides everything behind it.** Skipped jobs look harmless but are unverified: two dead credentials sat behind one broken test.
- **Things rot without any code change.** A runner upgrade broke a test library, and idle or expiring tokens stopped working. A pipeline needs to run regularly to be trusted.
- **Weekly scheduled failures are easy to ignore.** CodeQL failed 14 times before I looked.
- **Review a secret-scanner finding before silencing it**, and ignore specific fingerprints rather than whole files or rules. Say plainly which ignores are false positives and which are accepted risk.
- **A push scan and a full-history scan answer different questions.** Run the full one occasionally.
- **`Passed` is a statement about the quality gate**, not about the 46 security issues next to it.

## 📸 Evidence
- [SonarCloud analyzing again — gate `Passed`, with the open issue counts and 0.0% coverage](../images/screenshots/s10-sonarcloud-analysis-restored.png)

---

# 📊 Current Capabilities (as of Session 10)

## Done
- Both repos on stable, corruption-free git, outside OneDrive sync
- Consolidated, single-source-of-truth CI pipeline, verified with a fully green live run (restored 2026-12-08 after a month red, Session 10)
- CodeQL analysis of Go, Java and JavaScript/TypeScript on push, PR and weekly
- Real unit tests running per service, all image variants build/scan/sign/push successfully
- `repository_dispatch` fires successfully to the automation repo on every push to `main`
- Local kind cluster + ArgoCD running and stable
- Automation repo's chart is a real, working umbrella chart (11 vendored subcharts), `deploy.yaml` and its committed secrets are gone
- All 11 services deploy and run correctly. Verified paths: `ui → catalog → mariadb` (an actual HTTP request, Session 7) and `orders → orders-db` via `/actuator/health` and `GET /orders` (Session 8), and a real browser checkout persisted a row (`ui → checkout → orders → orders-db`, Sessions 8–9). The upstream checkout never forwards cart contents, so the `carts` leg of an order is not exercised end to end
- ArgoCD manages the `revive-dev` environment declaratively from GitHub, auto-sync + self-heal
- GitOps verified in both directions on a live cluster (Session 9): Git commits roll out and back with no `kubectl`, and manual drift is reverted by `selfHeal`
- ArgoCD installed by hand from an empty `argocd` namespace (Session 9), reproducible from the automation repo README
- `.gitattributes` in both repos enforces LF endings; Git works from both Windows and WSL (SSH key set up in WSL)
- `revive-production` Application exists, manual-sync only, not yet tracking a real release

## Not Yet Done
- No receiving workflow in the automation repo for the `repository_dispatch` event yet — it fires, but nothing listens for it, so image tag bumps still require a manual chart edit
- Two credentials in the chart are still plaintext-ish (base64-encoded, not encrypted) — the two MariaDB auth passwords ("testing") inherited from the vendored charts' defaults; Sealed Secrets remediation (planned since Session 1) hasn't happened yet
- No NetworkPolicies, Pod Security Admission, or cluster-side signature verification yet
- No DAST scanning yet (needs a live deployed target — now exists, wasn't wired up this session)
- Old Jenkinsfiles and `docker-compose.yml`-as-deploy-path artifacts in the automation repo still present
- Report-only CI findings (Semgrep, Trivy, govulncheck: 39, npm audit: 96) not yet triaged
- Spring Boot Actuator fully exposed on `cart`/`orders`/`ui`; `checkout` has no unit test coverage
- `revive-production` Application not yet pointed at a real release artifact
- SonarCloud findings (46 security, 108 reliability at 2026-12-08) not triaged; test coverage is not measured at all
- Nothing warns before the CI tokens (SonarCloud, Docker Hub, CD dispatch) expire
- ArgoCD's `prune` (deleting a resource that is removed from Git) has not been exercised — only replica-count changes were tested
- ArgoCD finds changes by polling (about every 3 minutes); there is no GitHub webhook
- No readiness probes on the app charts, so ArgoCD `Healthy` / `1/1 Running` does not prove a service is actually ready

---

# 🚀 Planned Roadmap

## Short-Term (next few working sessions)
- Wire the `repository_dispatch` → automation-repo receiving workflow so a commit in the app repo flows untouched-by-hand into a running pod in kind (the last piece of the CI→CD loop)
- Rotate the MariaDB credentials still inherited from the vendored charts' defaults and replace them with Sealed Secrets
- Chart hardening found in Session 8: add readiness/liveness probes to the app charts, a config checksum annotation so ConfigMap/Secret changes roll pods, fix the overlapping PodDisruptionBudgets, and stop pairing `pullPolicy: Always` with `:latest`
- Exercise ArgoCD `prune` deliberately: remove a small resource from the chart, push, and confirm ArgoCD deletes it from the cluster
- Triage the report-only findings (Semgrep, Trivy, govulncheck, npm audit): fix the Spring Boot Actuator over-exposure, decide on a remediation plan for the frozen npm/Go dependency baselines before flipping any gate to blocking
- Write real unit test coverage for `checkout`
- Triage the SonarCloud security issues, and feed coverage reports (JaCoCo, Go cover, lcov) to SonarCloud so coverage is measured
- Note each CI token's expiry date and renew before it lapses; update actions that still target Node.js 20

## Mid-Term
- Add NetworkPolicies (with an explicit note on kind's default CNI not enforcing them without Calico), Pod Security Admission labels on namespaces, and fix the `assets` service's inconsistent security context
- Flip Trivy/Semgrep/govulncheck/npm audit from report-only to real gates once each baseline is triaged
- Retire the automation repo's docker-compose-based deploy Jenkinsfile now that ArgoCD sync is proven working
- Convert at least one service's Dockerfile (catalog is easiest) to actually compile from local source instead of relabeling AWS's pre-built image

## Long-Term
- OWASP ZAP baseline DAST scan against the running kind `ui` service (scheduled/manual)
- Cluster-side cosign signature verification (admission-controller enforcement), not just sign-and-publish
- Production promotion path: point `revive-production`'s Application at a real semver release tag, gated by the existing `validate-release-tag` CI job
- Full README/documentation polish in both repos reflecting the finished architecture
- Consider whether a low-cost managed Kubernetes target (vs. local kind) is worth adding for a more "always-on" portfolio demo
- Optionally replace ArgoCD's Git polling with a webhook (needs a reachable endpoint — a relay/tunnel for a local kind cluster) so syncs are immediate
- Optionally switch the commit author email to GitHub's `@users.noreply.github.com` address for new commits (existing history keeps the old one)

---

# ✍️ Maintainer
Cyprien Temateu
DevOps / DevSecOps — Cybersecurity Track
`Revive E-Commerce Platform — DevSecOps Rebuild`
