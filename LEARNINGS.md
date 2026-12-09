# LEARNINGS — cibmtr-reporting-ig

## 2026-10-01 — IG publish pipeline + GitLab Docker handoff

**Context:** Wiring the GitHub IG build/publish workflow to the GitLab Docker
build (cibmtr-ig-lp-docker) and standardizing the publish branch.

**Learned:**
- `ig-build-publish.yml` is the real build (SUSHI + HL7 IG Publisher). It
  renders to `build/output/`, assembles `publication/web-root/cibmtr-reporting`,
  deploys to GitHub Pages, AND commits the rendered web-root to the
  **`deploy-ready`** branch (orphan branch, force-pushed).
- The GitLab Docker build consumes the **committed `publication/web-root/
  cibmtr-reporting` dir from a GitHub branch**, NOT the Actions artifact or
  Pages output. It clones via `Dockerfile` (cibmtr-builder `git clone -b`) and
  detects changes via `ci/check-upstreams.sh` (`git ls-remote <ref>`).
- The canonical handoff branch is **`deploy-ready`** — hla, matchsync, and
  matchsync-donor all pull from it. CIBMTR was the odd one out (pinned to
  `feature/V12_Final`) only because a now-deleted per-branch workflow
  (`Webroot Deploy-*.yml`) committed output back into that feature branch.
- GitHub Pages serves ONE source at a time — "any branch publishes to the
  public page" means last-writer-wins on the same URL; no per-branch URL
  without extra infra.
- The old `Webroot Deploy-*.yml` shared the SAME `concurrency` group as
  `ig-build-publish.yml`, so the two cancelled each other on push. Removing it
  fixed feature-branch publishing.

**Apply when:** Changing how any nmdp-ig IG feeds the GitLab Docker container,
or debugging why the container shows stale IG content. Point Docker/CI at
`deploy-ready`; restrict the deploy-ready commit to `main` so in-progress
feature work can't leak into the production Docker path.

**Gotchas:**
- Writes to `nmdp-ig/cibmtr-reporting-ig` require the **`jbrelsf2-nmdp`** gh
  account (admin). The other logged-in account (`jasonbrelsford`) has read-only
  access, and GitHub masks "no write" as a misleading **404** on content API
  calls. `gh auth switch --user jbrelsf2-nmdp` before writing.
- `main` is now branch-protected (PR required, enforce_admins on). Direct
  pushes/merges are rejected — land changes via `gh pr create` + `gh pr merge`.
- GitLab project ID for cibmtr-ig-lp-docker is `31733540`; default branch is
  `develop` (protected, triggers prod Docker build on merge).


## 2026-10-01 — Landing page IG versions + Pages config

**Context:** Making the cibmtr-ig-landing version cards self-update, and
cleaning the stale GitHub Pages source branch.

**Learned:**
- IG version is authoritative in `sushi-config.yaml` (`version:`) and rendered
  into the IG's own banner by the IG Publisher automatically — do NOT hand-edit
  the banner.
- Published IGs do NOT emit a root `package.json` in the web-root, but DO emit
  `ImplementationGuide-*.json` at the served root, which contains `"version"`.
  Use that as the machine-readable version source. Filenames differ per IG:
    - cibmtr: ImplementationGuide-nmdp.fhir.cibmtr-reporting.json
    - matchsync: ImplementationGuide-nmdp.fhir.matchsync.json
    - matchsync-donor: ImplementationGuide-nmdp.fhir.donor-patient.json
    - hla: ImplementationGuide-hla-reporting.json (hla web-root is the repo
      ROOT on deploy-ready, not publication/web-root/)
- The landing page (`cibmtr-ig-landing`, default branch **master**) is baked
  into the GitLab Docker image at build time and served same-origin with
  `/ig/<name>/` under one Apache vhost — relative `fetch()` works, no CORS.
- **CSP gotcha:** apache.conf main-site CSP is `script-src 'self'` with NO
  `unsafe-inline`. Inline `<script>` is blocked — must use an external .js.
  `fetch` is fine (governed by default-src 'self').
- GitHub Pages `source.branch` cannot be cleared to a nonexistent branch via
  the API; when `build_type=workflow` it's ignored anyway. Point it at a real
  branch (`main`) to kill a stale reference.

**Apply when:** Surfacing IG versions anywhere downstream, or adding JS to the
landing page (use external script, read ImplementationGuide-*.json).


## 2026-10-01 — publish-update failures (path doubling + bad archived package)

**Context:** `Run publish-update` step in ig-build-publish.yml exited 1 on every
build (two red annotations in Actions). Diagnosed and fixed.

**Learned:**
- **publish-update `-folder` must be the WEB ROOT**, not the IG dir. It locates
  each IG by appending (canonical − website.url) to `-folder`. For
  package nmdp.fhir.cibmtr-reporting, canonical=.../ig/cibmtr-reporting and
  url=.../ig, so it appends /cibmtr-reporting. Pointing -folder at
  publication/web-root/cibmtr-reporting doubled it →
  .../cibmtr-reporting/cibmtr-reporting/<ver> → "not found". Fix: -folder =
  publication/web-root, stage publish-setup.json + package-list.json there.
  history.html still lands in web-root/cibmtr-reporting/ (the resolved IG dir).
  Changing the layout-rule `destination` does NOT fix it — the -folder arg does.
- **package-list.json must list exactly the version folders that exist** on
  deploy-ready. It had 11 versions but only 6 folders exist (0.1.6, 0.1.8,
  0.1.9, 0.1.10, 0.1.11, 0.1.12). Phantom versions → "path not found".
- **"the package at .../package.tgz is not suitable for publication" = the
  `notForPublication:true` flag** inside that version's package.tgz
  package.json. Confirmed against IGPackageChecker.java source: isNotForPublication()
  throws; the url mismatch (file://D:\...) is only a non-fatal Problem #15
  println. 0.1.9 was built locally as a draft with the flag set. Fix: untar,
  remove notForPublication (and fix url), repack with identical structure
  (`tar --no-recursion -T filelist` to avoid adding dir entries), commit to
  deploy-ready. Durable: Prepare web-root copies existing 0.* dirs forward.
- **Residual header.template error** at publish-update's final history step is
  pre-existing, wrapped in continue-on-error, and compensated by the "Apply
  CIBMTR theme to history page" step. Not fatal.

**Gotchas:**
- `gh run view --log` returns EMPTY for in-progress/not-fully-complete runs —
  do NOT treat an empty grep as "no errors". Use the live job-log API
  (`actions/jobs/<id>/logs`) or step `.conclusion` for authoritative state.
- Fetch package.tgz via raw.githubusercontent.com, NOT the contents API
  download_url (which returns a non-gzip blob).
- Workflow triggers only on push to main + feature/**. For other branch
  prefixes use `gh workflow run --ref <branch>` (workflow_dispatch). Keep work
  on feature/** per team convention.

**Apply when:** IG publish-update fails; adding/removing IG versions; any
archived version artifact rejected at publication.


## 2026-10-14 — publish-update fixes were diagnosed but never landed in the workflow

**Context:** Re-investigating why run 36942073679 (workflow_dispatch on main)
published a single-version, no-history site despite a green check.

**Learned:**
- The three publish-update defects recorded on 2026-10-01 (wrong `-folder`,
  stale `package-list.json`, missing `-templates`) were **fixed only on the
  deploy-ready ARTIFACTS, never in `.github/workflows/ig-build-publish.yml` on
  main.** The workflow still had `-folder publication/web-root/cibmtr-reporting`,
  no `-templates`, and `cp build/package-list.json`. So every run kept failing
  the history step silently. Lesson: when a learning says "Fix: do X", verify X
  is actually committed to the source of truth, not just patched downstream.
- Confirmed the null-path crash is the `-templates` omission, exactly:
  `IGWebSiteMaintainer.execute(... templateSrc)` -> `HistoryPageUpdater
  .updateHistoryPage(..., templateSrc, ...)` -> `loadTemplate(templateSrc,
  "header.template")` with templateSrc=null (publisher 3.0.0 source).
- Correct `-publish-update` layout, verified locally with publisher 3.0.0 jar:
  `-folder publication/web-root` (web root), `publish-setup.json` at web root,
  `package-list.json` ONLY in the IG dir (a web-root copy -> scanForIgs sees a
  bogus 2nd IG, "found 2 IGs" + null-path error), `-history <history-template
  clone>`, `-templates publication/web-root/history-templates`.
- `build/package-list.json` tops out at 0.1.10; the authoritative full list
  (incl 0.1.11/0.1.12) is the one carried forward from deploy-ready. Source the
  reconciled list from `/tmp/existing-deploy/.../package-list.json` first.
- `continue-on-error: true` on publish-update + a green deploy job is why this
  stayed invisible. Added a "Verify history page was generated" step that fails
  the run when history.html is absent.

**Apply when:** Touching ig-build-publish.yml publish-update; or any time a
LEARNINGS entry claims a fix — confirm it's in the committed workflow/source,
not only in generated artifacts.

**Gotcha:** `gh run view <id> --log` returns empty for runs past log retention;
use `actions/runs/<id>/jobs` step `.conclusion` + the annotations instead.
