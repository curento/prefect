# Test Plan (Pre-Merge, Release & Multi-Stage Promotion)

Standard checklist for safely patching, testing, publishing, and promoting Prefect upgrades across **`development`**, **`non-production`**, and **`production`**.

> **Note:** `curento/prefect` only builds and publishes **immutable base Docker images and Python wheels** to Curento's central Artifact Registry (`ppx-prj-c-artifacts-49d7`). Nothing is deployed to Cloud Run until `curento/prefect-infra` is updated to consume the new version and promoted step-by-step: **`development`** (`ppx-ds-d-core-dc32`) -> **`non-production`** (`ppx-ds-s-core-57ca`) -> **`production`** (`ppx-ds-p-core-07f4`).
>
> **Never squash-merge or rebase** `release-prep/*` PRs into `release` — always use a **merge commit** (`gh pr merge --merge`) so upstream git tag ancestry stays intact for `git describe` versioning.

### Environments & Repositories

| Stage / Role | Repository / Service | GCP Project | Prefect URL | Cloud SQL Instance / DB |
|---|---|---|---|---|
| Artifact publishing | `curento/prefect` (`release`) | `ppx-prj-c-artifacts-49d7` | — | — |
| Development | `curento/prefect-infra` (`prefect` Cloud Run) | `ppx-ds-d-core-dc32` | `https://prefect.dev.data.curentobank.com` | `ppx-it-d-core-ed45:europe-north1:dev-db1` (`d_prefect`) |
| Non-production (Stage) | `curento/prefect-infra` (`prefect` Cloud Run) | `ppx-ds-s-core-57ca` | `https://prefect.stage.data.curentobank.com` | `ppx-it-n-core-5251:europe-north1:non-prod-db1` (`s_prefect`) |
| Production | `curento/prefect-infra` (`prefect` Cloud Run) | `ppx-ds-p-core-07f4` | `https://prefect.prod.data.curentobank.com` | `ppx-it-p-core-7e1f:europe-north1:prod-db1` (`p_prefect`) |

---

## 0. Prerequisites: GCP Authentication & Local Tooling

Log in before running any local container build, IAP verification, or Cloud Run inspection:

- [ ] **Log in to your Google account** (CLI access):
  ```bash
  gcloud auth login
  ```
- [ ] **Set Application Default Credentials** (used by Python clients and GCP IAP auth):
  ```bash
  gcloud auth application-default login
  ```
- [ ] **Configure Docker authentication for Artifact Registry:**
  ```bash
  gcloud auth configure-docker europe-north1-docker.pkg.dev
  ```
- [ ] **Verify GitHub CLI authentication** (required for opening and merging release PRs):
  ```bash
  gh auth status
  ```
- [ ] **Verify read access to Artifact Registry and `development` Cloud Run:**
  ```bash
  gcloud auth list
  gcloud artifacts docker images list europe-north1-docker.pkg.dev/ppx-prj-c-artifacts-49d7/docker/prefect --limit=5
  gcloud run services describe prefect --project=ppx-ds-d-core-dc32 --region=europe-north1 --format='value(status.url,status.latestReadyRevisionName)'
  ```

---

## 1. Local Verification (`curento/prefect`)

Run these checks on `release-prep/<version>` (or your `[MMB]` feature branch) before pushing or merging.

- [ ] **Verify Curento's custom GCP IAP auth patches survived the merge intact:**
  ```bash
  git diff release...HEAD -- \
    'src/prefect/_internal/version_checking.py' \
    'src/prefect/client/orchestration/__init__.py' \
    'src/prefect/_internal/websockets.py' \
    'src/prefect/client/iap_auth.py' \
    'src/prefect/settings/models/api.py' \
    'src/prefect/settings/models/client.py' \
    'src/prefect/settings/_types.py'
  ```
- [ ] **Audit for new standalone `httpx` clients bypassing `get_client()` / `IAPAuth`:**
  ```bash
  rg 'httpx\.(AsyncClient|Client)\(' \
    src/prefect/_internal/version_checking.py \
    src/prefect/client/ \
    src/prefect/events/ \
    src/prefect/logging/
  ```
- [ ] **Verify lockfile sync and targeted Python unit tests (IAP, version checking, settings, release scripts):**
  ```bash
  uv sync --locked --extra gcp-iap
  uv run pytest \
    tests/_internal/test_version_checking.py \
    tests/test_settings.py \
    tests/client/test_prefect_client.py -k "CheckServerVersion or version_check or iap" -x
  bash scripts/test-release-version-lib.sh
  bash scripts/test-mmb-release-lib.sh
  ```
- [ ] **Verify `ui-v2` builds and passes block-document schema tests:**
  ```bash
  (cd ui-v2 && npm ci --legacy-peer-deps && npm run build && npm test -- schema-form-input-block-document)
  ```
- [ ] **Build the Python 3.13 base Docker image locally (matching `prefect-infra`) and smoke-test IAP imports:**
  ```bash
  docker build \
    --platform linux/amd64 \
    --build-arg PYTHON_VERSION=3.13 \
    --build-arg PREFECT_EXTRAS='[redis,client,otel,gcp-iap]' \
    -t prefect-local:test .

  docker run --rm prefect-local:test prefect version
  docker run --rm prefect-local:test python -c "from prefect.client.iap_auth import IAPAuth, IAPTokenManager; print('IAP imports OK')"
  docker run --rm prefect-local:test python -m pip list
  ```
- [ ] **Confirm git tag ancestry resolves to the intended version** (must show `<version>`, not an older release):
  ```bash
  git describe --tags --abbrev=0 --match "[0-9]*.[0-9]*.[0-9]*" --exclude "*-mmb" HEAD
  ```

---

## 2. Pull Request, CI & Merge (`curento/prefect`)

- [ ] Ensure **MMB - Sync Main & Tags** ([`mmb-sync-main.yaml`](https://github.com/curento/prefect/actions/workflows/mmb-sync-main.yaml)) has been run so upstream `<version>` and integration tags exist on `origin`.
- [ ] Open a PR from `release-prep/<version>` (or feature branch) -> `release`: [Pull Requests](https://github.com/curento/prefect/pulls).
- [ ] Confirm [MMB - Unit tests](https://github.com/curento/prefect/actions/workflows/mmb-python-tests.yaml) are all green:
  - Server, Database, Orchestration, Client, Runner/Worker/CLI test suites (`postgres:14`, Python `3.12`)
  - `Verify test selection coverage`
  - `docker, python:3.12` (local Docker image build + `prefect version` + docker service tests)
  - `typesafety`
- [ ] Merge into `release` using a **merge commit** (never `--squash` or `--rebase`):
  ```bash
  gh pr merge --merge
  ```

---

## 3. Publish Immutable Artifacts to Artifact Registry (`ppx-prj-c-artifacts-49d7`)

Publishing a new upstream version (`x.y.z`) or fork patch (`x.y.z.postN`) leaves all existing versions untouched — staging and production are unaffected until explicitly updated in `curento/prefect-infra`.

- [ ] **Dry run first:** Dispatch [MMB - Release Packages](https://github.com/curento/prefect/actions/workflows/mmb-release-packages.yaml) on `release`:
  - `release_python`: `true`
  - `release_docker`: `true`
  - `build_integrations`: `true` (or `false` for core-only `.postN` patches)
  - `version_post`: empty for new upstream release (`3.9.6`), or `1` (etc.) for fork-only patches (`3.9.6.post1`)
  - `dry_run`: **`true`**
- [ ] Inspect the job summary and logs to confirm the resolved versions for `prefect` and allowlisted integrations (`prefect-gcp`, `prefect-dbt`, `prefect-shell`).
- [ ] **Real publish:** Re-dispatch [MMB - Release Packages](https://github.com/curento/prefect/actions/workflows/mmb-release-packages.yaml) on `release` with `dry_run`: **`false`**.
- [ ] Verify published artifacts exist in GCP Artifact Registry:
  - [Python packages (`ppx-prj-c-artifacts-49d7/python`)](https://console.cloud.google.com/artifacts/browse/ppx-prj-c-artifacts-49d7/europe-north1/python?project=ppx-prj-c-artifacts-49d7) — confirm `prefect==<version>` (and allowlisted integrations).
  - [Docker images (`ppx-prj-c-artifacts-49d7/docker/prefect`)](https://console.cloud.google.com/artifacts/docker/ppx-prj-c-artifacts-49d7/europe-north1/docker/prefect?project=ppx-prj-c-artifacts-49d7) — confirm `<version>-python3.11`, `<version>-python3.12`, `<version>-python3.13`.
  - Confirm annotated `<version>-mmb` git tag was created on `curento/prefect`.

---

## 4. Stage 1 — Build & Validate in `development` (`ppx-ds-d-core-dc32`)

Validate end-to-end in `development` using a feature branch in `curento/prefect-infra` before merging to `main` or touching `non-production`.

### 4.1 Update `curento/prefect-infra` on a feature branch
- [ ] Update `server/Dockerfile` `FROM` image to `europe-north1-docker.pkg.dev/ppx-prj-c-artifacts-49d7/docker/prefect:<version>-python3.13`.
  - *(Note: upstream `3.9.1` PR `#23201` added SQLAlchemy 2.1 server compatibility; keep `"sqlalchemy[asyncio]>=2.0,<2.1"` during the initial upgrade and test removing that pin separately if desired.)*
- [ ] Update `worker-gcp/Dockerfile` in lockstep:
  - `FROM europe-north1-docker.pkg.dev/ppx-prj-c-artifacts-49d7/docker/prefect:<version>-python3.13`
  - `"prefect[gcp-iap]==<version>"` (must match `FROM`; note `pip` will not resolve `.postN` unless pinned explicitly)
  - Optionally bump `"prefect-gcp==<latest-mmb-version>"` (e.g., `0.7.0` from `3.9.6`) if needed for worker CVEs.
- [ ] *(Optional)* Build both `prefect-infra` images locally to verify imports and versions before dispatching CI:
  ```bash
  docker build --platform linux/amd64 -t prefect-infra-server:local ./server
  docker run --rm prefect-infra-server:local python -c "import prefect, sqlalchemy; print(prefect.__version__, sqlalchemy.__version__)"

  GAR_TOKEN=$(gcloud auth print-access-token) \
    docker build --platform linux/amd64 --secret id=gar_token,env=GAR_TOKEN -t prefect-infra-worker:local ./worker-gcp
  docker run --rm prefect-infra-worker:local python -c "import prefect, prefect_gcp, google.auth; from prefect.client.iap_auth import IAPAuth; print(prefect.__version__, prefect_gcp.__version__)"
  ```

### 4.2 Build & deploy to `development`
- [ ] In `curento/prefect-infra` Actions, dispatch [Full Release (Dispatch)](https://github.com/curento/prefect-infra/actions/workflows/full-release-dispatch.yaml):
  - **Use workflow from:** `<feature-branch>`
  - **environment:** `development`
- [ ] Record the exact **`RELEASE_TAG`** produced by the build job (e.g., 7-char git SHA). You will promote **this exact tag** without rebuilding.

### 4.3 Verify `development` (`ppx-ds-d-core-dc32`)
- [ ] **Cloud Run revision health:** [Cloud Run `prefect` (`ppx-ds-d-core-dc32`)](https://console.cloud.google.com/run/detail/europe-north1/prefect/revisions?project=ppx-ds-d-core-dc32) — confirm all 3 containers (`cloud-sql-proxy`, `server`, `worker-cloud-run`) started cleanly with zero crash loops.
- [ ] **Server logs:** Check [Cloud Run logs (`ppx-ds-d-core-dc32`)](https://console.cloud.google.com/run/detail/europe-north1/prefect/logs?project=ppx-ds-d-core-dc32) for clean Alembic DB migrations, zero SQLAlchemy scheduler errors, and healthy `/api/admin/version` responses.
- [ ] **Worker logs:** Confirm `worker-cloud-run` connects to `http://localhost:4200/api` and polls `"Cloud run work pool"` (`cloud-run-v2`) without import or auth errors.
- [ ] **Prefect UI:** Open [https://prefect.dev.data.curentobank.com](https://prefect.dev.data.curentobank.com) — verify **Work Pools** (`Cloud run work pool` healthy), **Deployments**, **Flow Runs**, and **Blocks** (open an existing block document form to confirm block `$ref` rendering works).
- [ ] **GCP IAP authentication test (client -> server):** From a local environment or client configured with `PREFECT_API_URL=https://prefect.dev.data.curentobank.com/api` and `PREFECT_API_IAP_ENABLED=true`, run a live IAP-authenticated API call and version check:
  ```bash
  prefect server services ls   # or: prefect work-pool ls
  ```
  Confirm HTTP 200 (no 401/403 from IAP on `/admin/version` or API endpoints, and WebSocket event/log streaming connects cleanly).
- [ ] **End-to-end smoke flow run:** Trigger a small, non-destructive deployment in `development` on `"Cloud run work pool"` and confirm the worker spawns a Cloud Run Job that reaches `Completed` with logs visible in the UI.
- [ ] **Aikido re-scan:** Confirm `curento/prefect` (`release`) and the newly built `prefect-infra-server:<RELEASE_TAG>` / `prefect-infra-worker-gcp:<RELEASE_TAG>` images clear the target CVEs in Aikido.

---

## 5. Stage 2 — Promote Exact Tag to `non-production` (`ppx-ds-s-core-57ca`)

- [ ] Review and merge the `curento/prefect-infra` PR into `main`.
  - *(Recommended: if `main` creates a new merge commit SHA, run **Full Release (Dispatch)** on `main` -> `development` once so the promoted `RELEASE_TAG` matches `main` HEAD and is verified in `development` first.)*
- [ ] Dispatch [Deploy to Cloud Run (Dispatch)](https://github.com/curento/prefect-infra/actions/workflows/deploy-to-cloud-run-dispatch.yaml) on `main`:
  - **release-tag:** `<RELEASE_TAG>` (exact tag verified in `development`)
  - **environment:** `non-production`
- [ ] **Verify `non-production` (`ppx-ds-s-core-57ca`):**
  - [ ] Revision healthy and serving 100% traffic in [Cloud Run `prefect` (`ppx-ds-s-core-57ca`)](https://console.cloud.google.com/run/detail/europe-north1/prefect/revisions?project=ppx-ds-s-core-57ca).
  - [ ] `server` and `worker-cloud-run` logs clean in [Cloud Run logs (`ppx-ds-s-core-57ca`)](https://console.cloud.google.com/run/detail/europe-north1/prefect/logs?project=ppx-ds-s-core-57ca) across at least one scheduler tick.
  - [ ] UI loads at [https://prefect.stage.data.curentobank.com](https://prefect.stage.data.curentobank.com) and `"Cloud run work pool"` reports an active worker.
  - [ ] IAP-authenticated CLI/client call succeeds against `https://prefect.stage.data.curentobank.com/api`.
  - [ ] Trigger or observe a staging flow run completing end-to-end on `"Cloud run work pool"`.

---

## 6. Breaking-Change & Downstream Compatibility Check

Before promoting to `production`, confirm no surprises for downstream callers:

- [ ] Search across the org for Prefect version pins and IAP settings: [GitHub org code search](https://github.com/search?q=org%3Acurento+PREFECT_API_IAP+OR+prefect-gcp&type=code).
- [ ] Confirm downstream flow repos (`analytics-dw-tests`, `analytics-reporting`, `analytics-adhoc`, `analytics-streamlit`, etc.) remain decoupled on their own lockfiles (`poetry.lock` / `uv.lock`) and stay compatible with the upgraded server API version (`3.9.x` server is backwards-compatible with `3.x` clients).
- [ ] Review upstream release notes for dependency floor or behavior changes affecting consumers upgrading their client packages later (for `3.9.6`: `fastapi>=0.165,<0.166`, `redis>=8.2.0`, `apprise>=2.2,<3`, `websockets<18`, non-root Docker user support, and strict `key=value` for `prefect deployment run --param`/`--job-variable`).

---

## 7. Stage 3 — Promote to `production` (`ppx-ds-p-core-07f4`) & Rollback

### 7.1 Capture rollback baseline before deploying
- [ ] Record the currently active production Cloud Run revision and `deploy-tag`:
  ```bash
  gcloud run services describe prefect \
    --project=ppx-ds-p-core-07f4 \
    --region=europe-north1 \
    --format='value(status.latestReadyRevisionName,spec.template.metadata.labels.deploy-tag)'
  ```

### 7.2 Deploy to `production`
- [ ] Dispatch [Deploy to Cloud Run (Dispatch)](https://github.com/curento/prefect-infra/actions/workflows/deploy-to-cloud-run-dispatch.yaml) on `main`:
  - **release-tag:** `<RELEASE_TAG>` (exact tag verified in `development` and `non-production`)
  - **environment:** `production`

### 7.3 Verify `production` (`ppx-ds-p-core-07f4`)
- [ ] New revision is healthy and serving 100% traffic in [Cloud Run `prefect` (`ppx-ds-p-core-07f4`)](https://console.cloud.google.com/run/detail/europe-north1/prefect/revisions?project=ppx-ds-p-core-07f4).
- [ ] Monitor [Cloud Run logs (`ppx-ds-p-core-07f4`)](https://console.cloud.google.com/run/detail/europe-north1/prefect/logs?project=ppx-ds-p-core-07f4) for 5–10 minutes across multiple scheduler ticks (`server`, `worker-cloud-run`, `cloud-sql-proxy`).
- [ ] Open [https://prefect.prod.data.curentobank.com](https://prefect.prod.data.curentobank.com) and confirm UI, work pool (`Cloud run work pool`), deployments, and blocks load cleanly.
- [ ] Verify the next scheduled or manual production flow run executes and completes cleanly.

### 7.4 Fast Rollback Procedure (if any issue occurs in `production`)
- **Option A — Immediate traffic shift (seconds):**
  ```bash
  gcloud run services update-traffic prefect \
    --project=ppx-ds-p-core-07f4 \
    --region=europe-north1 \
    --to-revisions=<PREVIOUS_REVISION_NAME>=100
  ```
- **Option B — Re-deploy previous immutable tag via GitHub Actions:**
  - Dispatch [Deploy to Cloud Run (Dispatch)](https://github.com/curento/prefect-infra/actions/workflows/deploy-to-cloud-run-dispatch.yaml) on `main` with `environment = production` and `release-tag = <PREVIOUS_DEPLOY_TAG>`.
- *(Note on DB migrations: if a Prefect upgrade applied forward-only Alembic migrations on Cloud SQL, verify migration backward compatibility or restore from Cloud SQL automated backup before downgrading across minor versions. Within `3.9.x` patch releases, schema changes are additive/compatible.)*

---

## 8. Runbook: Work in `curento/prefect-infra` (Step-by-Step)

Run these steps in order. Each stage must be verified before moving to the next. Replace `<version>` with `3.9.6` (or the version being promoted) and `<RELEASE_TAG>` with the exact tag produced by **Full Release (Dispatch)**.

### 8.0 Record baselines (before any change)
- [ ] Record the current `development` revision and URL (`ppx-ds-d-core-dc32`) for rollback:
  ```bash
  gcloud run services describe prefect \
    --project=ppx-ds-d-core-dc32 \
    --region=europe-north1 \
    --format='value(status.url,status.latestReadyRevisionName)'
  ```
  *(Last checked on 2026-12-10: `https://prefect-zimtgu6wda-lz.a.run.app`, revision `prefect-00010-x6g`.)*
- [ ] Confirm the target image tags exist in Artifact Registry:
  ```bash
  gcloud artifacts docker tags list europe-north1-docker.pkg.dev/ppx-prj-c-artifacts-49d7/docker/prefect | grep "<version>"
  ```
  Expected: `<version>-python3.11`, `<version>-python3.12`, `<version>-python3.13`. Use `<version>-python3.13` in `prefect-infra`.

### 8.1 Create the feature branch
- [ ] In your local clone of `curento/prefect-infra`:
  ```bash
  git checkout main && git pull
  git checkout -b upgrade/prefect-<version>
  ```

### 8.2 Update the server image (`server/Dockerfile`)
- [ ] Set `FROM` to:
  ```dockerfile
  FROM europe-north1-docker.pkg.dev/ppx-prj-c-artifacts-49d7/docker/prefect:<version>-python3.13
  ```
- [ ] Keep `"sqlalchemy[asyncio]>=2.0,<2.1"` for this first upgrade. Test removing it separately.

### 8.3 Update the worker image (`worker-gcp/Dockerfile`)
- [ ] Set `FROM` to the same `...prefect:<version>-python3.13` image.
- [ ] Pin the Prefect install to match exactly: `"prefect[gcp-iap]==<version>"`. `pip` will not resolve `.postN` versions unless they are pinned explicitly.
- [ ] *(Optional)* Bump `"prefect-gcp==0.7.0"` (from `3.9.6`) only if worker CVEs require it.

### 8.4 (Optional) Build both images locally
- [ ] Verify imports and versions before dispatching CI:
  ```bash
  docker build --platform linux/amd64 -t prefect-infra-server:local ./server
  docker run --rm prefect-infra-server:local python -c "import prefect, sqlalchemy; print(prefect.__version__, sqlalchemy.__version__)"

  GAR_TOKEN=$(gcloud auth print-access-token) \
    docker build --platform linux/amd64 --secret id=gar_token,env=GAR_TOKEN -t prefect-infra-worker:local ./worker-gcp
  docker run --rm prefect-infra-worker:local python -c "import prefect, prefect_gcp, google.auth; from prefect.client.iap_auth import IAPAuth; print(prefect.__version__, prefect_gcp.__version__)"
  ```

### 8.5 Commit, push, and open a PR
- [ ] Commit and push:
  ```bash
  git add server/Dockerfile worker-gcp/Dockerfile
  git commit -m "Upgrade Prefect to <version>"
  git push -u origin upgrade/prefect-<version>
  ```
- [ ] Open a PR from `upgrade/prefect-<version>` to `main` in `curento/prefect-infra`. Do not merge until `development` is verified (section 8.8).

### 8.6 Build and deploy to `development`
- [ ] Dispatch [Full Release (Dispatch)](https://github.com/curento/prefect-infra/actions/workflows/full-release-dispatch.yaml):
  - **Use workflow from:** `upgrade/prefect-<version>`
  - **environment:** `development`
- [ ] Record the exact **`<RELEASE_TAG>`** from the build job output. Promote this same tag later without rebuilding.

### 8.7 Verify `development` (`ppx-ds-d-core-dc32`)
- [ ] **Revisions:** [Cloud Run `prefect` revisions](https://console.cloud.google.com/run/detail/europe-north1/prefect/revisions?project=ppx-ds-d-core-dc32). The new revision is healthy and serving 100% of traffic. All three containers (`cloud-sql-proxy`, `server`, `worker-cloud-run`) are running with no crash loops.
- [ ] **Server logs:** [Cloud Run logs](https://console.cloud.google.com/run/detail/europe-north1/prefect/logs?project=ppx-ds-d-core-dc32). Alembic migrations completed, no SQLAlchemy scheduler errors, and `/api/admin/version` responds normally.
- [ ] **Worker logs:** `worker-cloud-run` connects to `http://localhost:4200/api` and polls `Cloud run work pool` (`cloud-run-v2`) with no import or auth errors.
- [ ] **UI:** Open [https://prefect.dev.data.curentobank.com](https://prefect.dev.data.curentobank.com). Check Work Pools, Deployments, Flow Runs, and Blocks. Open an existing block to confirm `$ref` rendering works.
- [ ] **IAP access:** From a machine with `PREFECT_API_URL=https://prefect.dev.data.curentobank.com/api` and `PREFECT_API_IAP_ENABLED=true`, run `prefect work-pool ls`. Expect no 401 or 403 from IAP, and WebSocket event and log streaming should connect.
- [ ] **Smoke flow run:** Trigger a small, non-destructive deployment on `Cloud run work pool`. Confirm the Cloud Run Job reaches `Completed` and its logs appear in the UI.
- [ ] **Aikido re-scan:** Confirm the `prefect-infra-server` and `prefect-infra-worker-gcp` images for `<RELEASE_TAG>` clear the target CVEs.

### 8.8 Merge and promote to `non-production` (`ppx-ds-s-core-57ca`)
- [ ] Merge the `curento/prefect-infra` PR into `main`.
- [ ] If `main` gets a new commit SHA, run **Full Release (Dispatch)** on `main` with `environment: development` once, so the verified tag matches `main`.
- [ ] Dispatch [Deploy to Cloud Run (Dispatch)](https://github.com/curento/prefect-infra/actions/workflows/deploy-to-cloud-run-dispatch.yaml):
  - **Use workflow from:** `main`
  - **release-tag:** `<RELEASE_TAG>`
  - **environment:** `non-production`
- [ ] Verify `non-production` the same way as `development`, using [https://prefect.stage.data.curentobank.com](https://prefect.stage.data.curentobank.com) and [Cloud Run `prefect` (`ppx-ds-s-core-57ca`)](https://console.cloud.google.com/run/detail/europe-north1/prefect/revisions?project=ppx-ds-s-core-57ca). Confirm one full scheduler tick with clean logs and one staging flow run that completes.

### 8.9 Promote to `production` (`ppx-ds-p-core-07f4`)
- [ ] Capture the current production revision and deploy tag (section 7.1). Write them down for rollback.
- [ ] Dispatch [Deploy to Cloud Run (Dispatch)](https://github.com/curento/prefect-infra/actions/workflows/deploy-to-cloud-run-dispatch.yaml) on `main`:
  - **release-tag:** `<RELEASE_TAG>` (same tag verified in `development` and `non-production`)
  - **environment:** `production`
- [ ] Verify as in section 7.3. Watch logs for 5–10 minutes across several scheduler ticks.
- [ ] If anything breaks, roll back using section 7.4 (Option A: traffic shift, or Option B: redeploy the previous tag).

---

## 9. Rollout Record: Prefect `3.9.6` (2026-12-10)

Final state of the `3.9.6` rollout. Use it as the reference for rollback and audits.

| Stage | GCP Project | Release Tag | Cloud Run Revision | Traffic | Status |
|---|---|---|---|---|---|
| Artifact publishing | `ppx-prj-c-artifacts-49d7` | `3.9.6` | — | — | Published (`prefect`, `prefect-dbt` `0.8.1`, `prefect-gcp` `0.7.0`) |
| Development (verify build) | `ppx-ds-d-core-dc32` | `789fe3f` (PR head) | `prefect-00011-s9n` | 100% (replaced) | Verified, smoke run green |
| Development (rebuilt from `main`) | `ppx-ds-d-core-dc32` | `4646b86` | `prefect-00012-4cl` | 100% | Smoke run green |
| Non-production | `ppx-ds-s-core-57ca` | `4646b86` | `prefect-00010-g2k` | 100% | Verified, staging flow run green |
| Production | `ppx-ds-p-core-07f4` | `4646b86` | `prefect-00010-45q` | 100% | Live, reported green |

**Rollback baseline (production before this rollout):** revision `prefect-00009-z2f`, release tag `70fe3fa`.

**Notes:**
- `prefect-shell` `0.3.7` was not re-uploaded during the `3.9.6` release. The registry already had that version from 2026-10-28, so the upload was rejected as a duplicate. Confirm the content matches before the next release.
- Both `prefect-infra` deploys ran from `main` after PR [#15](https://github.com/curento/prefect-infra/pull/15) was merged (merge commit `4646b86`).
- Image digests for `4646b86` matched in `non-production` and `production` (server `sha256:02131bb4...`, worker `sha256:2cb5e226...`).
