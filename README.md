# Reusable GitHub Actions Workflows

This repository contains reusable GitHub Actions workflows for automating common development and deployment tasks.

```mermaid
flowchart LR
    A["Service repo: push / pull request"] -->|"uses: reusable workflows"| B["workflows repo"]
    B --> C["Semantic Versioning"]
    B --> D["Python / Frontend Tests, Lint, E2E"]
    B --> E["Docker Build"]
    B --> F["Deploy Docker Service"]
    B --> G["Smoke Test"]
    B --> H["Generate MCP Server"]
    B --> I["PR Preview Environment"]
    B --> J["Send Notification / Create Issue"]
    D --> R["Self-hosted runners"]
    E --> R
    F --> R
    R --> S["Docker services behind Traefik"]
    G -->|"verifies"| S
```

## Available Workflows

### 1. AI-Powered Versioning
Automates semantic versioning using Google's Gemini API. It analyzes commit messages to determine the next version number, updates a `version.txt` file, and creates a new version tag.

**Documentation**: [docs/versioning.md](docs/versioning.md)

### 2. Docker Service Deployment
Automates deployment of Docker services to a self-hosted runner with comprehensive logging and error handling.

**Documentation**: [docs/deploy-docker.md](docs/deploy-docker.md)

### 3. Send Email Notification
Sends email notifications via Gmail SMTP with support for both default workflow status templates and custom HTML email bodies. Supports multiple recipients and robust error handling.

**Documentation**: [docs/send-email.md](docs/send-email.md)

### 4. Send Notification (Email + Discord)
Sends notifications via email and/or Discord from a single reusable workflow. Supports toggling each channel independently (email only, Discord only, or both by default) and shares common workflow metadata between the email template and Discord embed.

### 5. Smoke Test (Docker Compose)
Comprehensive post-deployment smoke test for Docker Compose stacks. Checks all containers are running, Docker healthchecks pass, database migrations succeeded, and HTTP health endpoints respond. Outputs per-service diagnostics on failure.

**Documentation**: [docs/smoke-test.md](docs/smoke-test.md)

### 6. Generate MCP Server
Automatically generates MCP (Model Context Protocol) servers from a service's OpenAPI specification. Each OpenAPI tag becomes a namespaced MCP tool group, making API endpoints available as tools for AI agents. Handles generator installation, spec normalization, API client patching, deployment, auth token refresh, and mcporter registration.

**Documentation**: [docs/generate-mcp.md](docs/generate-mcp.md)

### 7. PR Preview Environment
Manages Docker-based PR preview environments on a self-hosted runner. Spins up an isolated container stack per PR branch on open/sync (with a Traefik-routed public subdomain or Tailscale IP fallback) and tears it down on close. Posts and updates a PR comment with the live preview URL throughout the PR lifecycle.

**Documentation**: [docs/pr-demo.md](docs/pr-demo.md)

### 8. Frontend Tests
Runs a Node.js frontend test suite (Vitest) on a self-hosted runner with local disk caching for `node_modules`, optional build verification, Allure result uploads, and optional Prometheus Pushgateway coverage reporting. Input `runner` (default `ci-full`) can be set to `ci-light` — the test pool of the upsilon + polaris runners — for suites that fit in 2 GiB and need no `env_file_source`. Supports npm and pnpm (via corepack), configurable working directories, and failure notifications via email or Discord.

### 9. Cancel Previous Runs
Cancels any in-progress or queued runs of the same workflow on the same branch when a new run starts, preventing redundant CI work on rapid pushes.

### 10. Python Lint
Runs ruff check and ruff format on Python projects on a self-hosted runner. Supports configurable working directories and Python versions.

### 11. Python Tests
Runs a Python test suite (pytest) on a self-hosted runner (input `runner`; empty = `ci-light` when `env_file_source` is empty, else `ci-full`, since fetching the .env needs the ci-full-only antares ssh key) with Allure result uploads, optional coverage reporting via Prometheus Pushgateway, and failure notifications via email or Discord.

### 12. Frontend E2E Tests
Runs end-to-end tests (Playwright) for frontend projects on a self-hosted runner. Triggered via `workflow_dispatch` so E2E runs are decoupled from the main deployment pipeline.

### Runner lanes
Runners are split into three lanes. `deploy` (polaris, polaris-2) runs jobs that deploy to the servers (Deploy Docker). `ci-full` (polaris-3, polaris-4; E2E uses `ci-full` + `e2e`) runs heavy CI: tests, E2E, smoke, Docker build, MCP generation, versioning and notifications. `ci-light` (upsilon-standby-1/-2, label `ci-light` only, no node on PATH) runs light jobs whose job id is on the standby allowlist (currently Python Lint). Callers can still override `runner` / `runs_on`; only the defaults changed.

### CI concurrency
The CI-only workflows (Python Tests, Python Lint, Frontend Tests, Frontend E2E, Smoke Test) set a job-level `concurrency` group of caller workflow + ref + reusable workflow + working/source directory, so sibling calls within one caller run never cancel each other. On `pull_request` events and on `refs/heads/dev` a newer run cancels the superseded one; on every other ref (main, prod) `cancel-in-progress` is off and the run id is appended to the group, so nothing is cancelled or replaced in the queue. Deploy, build, publish, versioning and notification workflows deliberately have no concurrency.

### 13. Docker Build
Builds and pushes a Docker image to the self-hosted registry. Supports custom Dockerfile paths, build args, and image tagging strategies.

Optionally, set `transfer_target` to stream the built image straight into a target host's Docker daemon over ssh (`docker save | DOCKER_HOST=ssh://lab@astro-<target> docker load`) **instead of** pushing to the registry. This bypasses the Cloudflare 100 MB request-body cap that 413s large image layers on registry push. Pair it with `pull_image: false` on the `deploy-docker` step so the deploy uses the locally loaded image (no registry pull). See [SSH image transfer (Cloudflare 413 bypass)](docs/deploy-docker.md#ssh-image-transfer-cloudflare-413-bypass).

### 14. Create Issue
Creates a GitHub issue when a CI workflow fails, capturing the workflow run URL, branch, and commit SHA for traceability.

## PR CI

Every pull request runs `.github/workflows/pr-ci.yml` on the self-hosted `ci-light` lane. It checks that no workflow
uses a GitHub-hosted runner label, then runs yamllint (`.yamllint`), actionlint (`.github/actionlint.yaml` declares the
self-hosted labels `ci-light`, `ci-full`, `deploy`), ruff and pytest on `.github/scripts` and `.github/tests`.
Tools are pinned and installed into a throwaway venv. A green run of this check is the merge gate.

## Security: public repo and self-hosted runners

- This repo and other public 922-Studio repos (Portfolio, Studio, sweatvalley_bingo) run on self-hosted runners (polaris, upsilon) in the `Default` runner group.
- Fork pull requests from every external contributor need manual approval before any workflow runs (org + repo setting `all_external_contributors`, set 2026-12-01, OPS-298). Do not relax it.
- Never add `pull_request_target` or `workflow_run` triggers that check out or execute PR head code. Reusable workflows here must not assume a trusted caller ref.
- Keep `runs-on` to self-hosted labels only (enforced by the PR CI guard).

## Usage

To use this workflow in your own repository, create a new workflow file (e.g., `.github/workflows/release.yml`) with the following content:

```yaml
name: Create New Version

on:
  push:
    branches:
      - main

jobs:
  version:
    uses: <your-username>/<this-repo-name>/.github/workflows/versioning.yml@main
    with:
      gemini_api_key: ${{ secrets.GEMINI_API_KEY }}
      # Optional: Specify a self-hosted runner
      # runs-on: self-hosted
```

### Prerequisites

1.  **Gemini API Key:** You must have a Gemini API key. You can get one from [Google AI Studio](https://aistudio.google.com/app/apikey).

2.  **Add API Key as a Secret:** In your repository, go to `Settings > Secrets and variables > Actions` and add a new repository secret named `GEMINI_API_KEY` with your API key as the value.

3.  **Grant Permissions:** The workflow needs permission to push changes back to your repository. Go to `Settings > Actions > General` and under "Workflow permissions," select "Read and write permissions."

## How it Works

When triggered, the workflow will:

1.  Check out your repository's code.
2.  Find the most recent version tag.
3.  Gather all commit messages since that tag.
4.  Send the commit messages to the Gemini API to determine if the version bump should be `MAJOR`, `MINOR`, or `PATCH`.
5.  Update the `version.txt` file in your repository.
6.  Commit and push the updated `version.txt`.
7.  Create and push a new version tag.

For more detailed information, please see the [documentation](docs/versioning.md).

## License

License: MIT
