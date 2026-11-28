---
name: github-actions-cicd
description: Set up, deploy, or debug minimal GitHub Actions CI/CD pipelines for backend apps deployed from a branch push, especially Docker Compose services on VPS/EC2. Use when configuring deploy-on-push workflows, GitHub secrets, SSH deploys, self-hosted runners, health checks, gh auth workflow scope, Docker Compose redeploys, or failed GitHub Actions deploy jobs.
---

# GitHub Actions CI/CD

## Overview

Create the smallest reliable pipeline that tests the repo, deploys only after tests pass, and verifies the live service before declaring success. Keep secrets in GitHub Actions or the server `.env`; never commit runtime secrets.

For VPS/EC2 Docker Compose deployments, read `references/docker-compose-vps.md` for workflow templates, runner setup notes, and troubleshooting patterns.

## Workflow

1. Inspect the repo before editing.
   - Check the branch, remote, dirty state, test command, package manager, Dockerfile, Compose file, service name, exposed port, and health endpoint.
   - Prefer existing scripts and deployment conventions over adding new tooling.

2. Ask or infer the deployment contract.
   - Branch trigger, usually `dev` or `main`.
   - Deploy mode: GitHub-hosted runner over SSH, or self-hosted runner on the VPS.
   - VPS deploy directory, Docker Compose service name, public port, and expected health URL.
   - Whether deploy should run on push, manual dispatch, or both.

3. Choose the runner mode conservatively.
   - Use GitHub-hosted plus SSH when the VPS security group allows GitHub runner SSH access and the user is comfortable storing an SSH private key in GitHub secrets.
   - Use a self-hosted runner on the VPS when inbound SSH is locked down, deploys should avoid SSH secrets, or the user explicitly asks for an approved runner.
   - Treat a self-hosted runner as repo-to-server code execution. Confirm the user accepts that risk before installing it.

4. Implement the workflow in `.github/workflows/<name>.yml`.
   - Add `workflow_dispatch` even when deploy-on-push is requested.
   - Add `concurrency` for the target environment.
   - Split `test` and `deploy` jobs; make deploy depend on test.
   - Keep deploy commands explicit: fetch the branch, checkout/reset the server repo, build, recreate the service, wait for health, then print `docker compose ps`.
   - Add a retry loop around health checks. A container can accept the start command before Uvicorn/FastAPI or similar servers are actually ready.

5. Configure auth and secrets.
   - For SSH deploys, add `VPS_HOST`, `VPS_USER`, `VPS_PORT`, and `VPS_SSH_PRIVATE_KEY` with `gh secret set` or GitHub UI.
   - For self-hosted runners, do not pass SSH secrets unless another step needs them; the job runs on the server.
   - If `git push` fails with workflow-scope errors, refresh GitHub CLI auth with `gh auth refresh -h github.com -s workflow`.

6. Verify end to end.
   - Run local tests when practical.
   - Push the target branch and watch the run with `gh run list`, `gh run watch --exit-status`, and job logs.
   - Verify the deployed server checkout, `curl` the local health endpoint on the VPS, and check `docker compose ps`.
   - If a run fails, pull the job-level log before changing code.

## Troubleshooting Signals

- `curl: (56) Recv failure: Connection reset by peer` immediately after compose starts usually means the app is not ready yet. Add or tune a retry loop.
- `refusing to allow an OAuth App to create or update workflow` means the GitHub token lacks `workflow` scope.
- GitHub-hosted SSH timeouts usually mean the VPS security group does not allow the runner IP range; use a self-hosted runner or open SSH intentionally.
- Self-hosted runner stuck offline usually means the runner service is stopped, labels do not match `runs-on`, or the runner dependency set is incomplete.
- Docker Compose buildx/plugin errors can often be bypassed by `docker build -t <image> .` followed by `docker compose up -d --no-build --force-recreate <service>`.
