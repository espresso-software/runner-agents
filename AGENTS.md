# runner-agents

Self-hosted GitHub runner images (`builder/`, `ubi-agent/`, `deploy/`, each with `Dockerfile` + `version.json`) and playbooks that deploy them to k3s (`deploy.yml`, `cleanup.yml`, `docker.yml`, roles `deploy`, `cleanup`, `docker`). Workspace doc: `~/Projects/espresso-software/AGENTS.md`; skill `homelab-ops`.

## Triggers (`.github/workflows/`)
- `builder.yml`: push to non-`main` branches (paths `builder/**`, itself), PR to `main` (paths `builder/**`, `deploy.yml`, `docker.yml`, `roles/deploy/**`, itself), cron `0 12 * * 6`.
- `ubi-agent.yml`: push non-`main` (paths `ubi-agent/**`, its workflow and `.github/actions/*`), PR to `main` (similar paths, plus `roles/uat-deploy/**`, a dir that does not exist here), cron `0 12 * * 5`.
- `bootstrap-deploy.yml`, `docker.yml`: `workflow_dispatch` only.

## Deploy warning
A push to a non-`main` branch only builds and pushes `*.SNAPSHOT` images. The deploy, promote and cleanup jobs carry `if: github.event.pull_request || github.event_name == 'schedule'` (`ubi-agent.yml` lines 114, 143, 190; `builder.yml` lines 96, 134, 199), so real-host runs happen on a PR to `main` and on the weekly cron. They run `deploy.yml`/`cleanup.yml` via `espresso-software/actions/ansible/run-playbook@main`. Name the workflows before opening a PR.

- No job passes `hosts:`, so the action defaults to `-l all`. The plays are `hosts: k3s_managers` with `run_once: true`, so a run acts on one manager host across all clusters, not a chosen cluster. Which host is picked: unverified.
- `builder.yml` and `docker.yml` use `inventory_path: inventory/hosts.ini`, which does not exist (inventory has `hosts.yml`, `restricted.yml`, `bootstrap.yml`, `test.ini`). Effect on ansible: unverified.

## Validate
- `ansible` is not installed locally: no syntax-check possible. Read `on:`/`paths:` instead.
- Confirmed traps: `roles/uat-deploy` does not exist but is listed in `ubi-agent.yml` paths; `roles/docker` uses `docker.gid` while `group_vars` defines `docker.group_id`; the `'pi' in ansible_hostname` arm64 check never matches `*pl` hosts.
- Inventory/vars are submodules (`inventory/`, `group_vars/`, `host_vars/`); change them in their own repos.
