# Docker Compose VPS Deployment Reference

Use this reference when a backend repo deploys to a VPS/EC2 host with Docker Compose.

## Self-Hosted Runner Pattern

Use this when the runner is installed on the VPS and labels include `self-hosted`, OS, architecture, and a deploy label such as `dev-deploy`.

```yaml
name: Deploy dev

on:
  push:
    branches:
      - dev
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: deploy-dev
  cancel-in-progress: true

jobs:
  test:
    name: Test
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      # Replace these setup/test commands with the repo's actual stack.
      - name: Install uv
        uses: astral-sh/setup-uv@v5

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: uv sync --locked

      - name: Run tests
        run: uv run pytest

  deploy:
    name: Deploy to VPS
    runs-on: [self-hosted, Linux, ARM64, dev-deploy]
    needs: test
    environment: dev
    steps:
      - name: Deploy dev branch
        run: |
          set -euo pipefail

          cd /home/ec2-user/app
          git fetch origin dev
          git checkout dev
          git reset --hard origin/dev

          sudo docker build -t app-api:latest .
          sudo docker compose up -d --no-build --force-recreate api

          for attempt in {1..30}; do
            if curl -fsS http://127.0.0.1/health; then
              echo
              break
            fi

            if [ "$attempt" -eq 30 ]; then
              sudo docker compose logs --tail=100 api
              exit 1
            fi

            sleep 2
          done

          sudo docker compose ps
```

Adjust these fields for the project:

- `branches`: deployment branch.
- `runs-on`: exact self-hosted runner labels from GitHub.
- `cd /home/ec2-user/app`: server repo path.
- Docker image name, Compose service name, and health URL.
- Test setup commands.

## GitHub-Hosted SSH Pattern

Use this when GitHub-hosted runners can reach SSH on the VPS.

Required secrets:

- `VPS_HOST`
- `VPS_USER`
- `VPS_PORT`
- `VPS_SSH_PRIVATE_KEY`

Skeleton deploy job:

```yaml
deploy:
  name: Deploy to VPS
  runs-on: ubuntu-latest
  needs: test
  environment: dev
  steps:
    - name: Configure SSH
      run: |
        mkdir -p ~/.ssh
        install -m 600 /dev/null ~/.ssh/deploy_key
        printf '%s\n' "${{ secrets.VPS_SSH_PRIVATE_KEY }}" > ~/.ssh/deploy_key
        ssh-keyscan -p "${{ secrets.VPS_PORT }}" "${{ secrets.VPS_HOST }}" >> ~/.ssh/known_hosts

    - name: Deploy
      run: |
        ssh -i ~/.ssh/deploy_key -p "${{ secrets.VPS_PORT }}" "${{ secrets.VPS_USER }}@${{ secrets.VPS_HOST }}" '
          set -euo pipefail
          cd /home/ec2-user/app
          git fetch origin dev
          git checkout dev
          git reset --hard origin/dev
          sudo docker build -t app-api:latest .
          sudo docker compose up -d --no-build --force-recreate api
          for attempt in {1..30}; do
            curl -fsS http://127.0.0.1/health && break
            test "$attempt" -eq 30 && sudo docker compose logs --tail=100 api && exit 1
            sleep 2
          done
          sudo docker compose ps
        '
```

## Server Checklist

- Docker and Docker Compose plugin are installed.
- The repo exists at the deploy path and can fetch the deployment branch.
- `.env` exists on the server and is not committed.
- The Compose file maps the expected public port, for example `80:8000`.
- The cloud firewall/security group allows the public app port.
- For self-hosted runners, the runner service is enabled and online:

```bash
sudo systemctl status 'actions.runner.*'
```

## Useful Commands

```bash
gh auth status -h github.com
gh auth refresh -h github.com -s workflow
gh secret set VPS_HOST --body '<host>'
gh run list --branch dev --limit 5
gh run watch <run-id> --exit-status
gh run view <run-id> --job <job-id> --log
```

On the VPS:

```bash
cd /home/ec2-user/app
git rev-parse --short HEAD
curl -fsS http://127.0.0.1/health
sudo docker compose ps
sudo docker compose logs -f api
```
