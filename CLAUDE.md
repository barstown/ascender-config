# ascender-config

Configuration as code for Kyle's Ascender instance (CIQ's AWX fork): settings,
SSO, organizations, teams, credentials, projects, inventories, templates and
schedules, applied through the Ascender API. The Kubernetes deployment is in a
different repo (see "Related repos"). This file carries the context from the
session that deployed Ascender and created this scaffold (2026-12-27).

## Status

- Scaffold only. Every `config/**/*.yml` file holds commented-out examples, so
  nothing is applied yet. Not yet a git repo; Kyle runs `git init`.
- Checked offline with a scratch Ansible (ansible-core 2.22.1, ansible-lint
  26.11.1, `ctrliq.ascender` 25.7.3): ansible-lint passes the `production`
  profile, both playbooks pass `--syntax-check`, and `configure.yml --check`
  with a placeholder token runs `dispatch` with every role skipped.
- Never run against a live instance. `inventory/home.yml` has the placeholder
  `controller_hostname: ascender.example.com`; Kyle fills in the real host.
- Next steps: `mise trust && mise install && mise run deps`, set the host,
  create and SOPS-encrypt `config/home/secrets.sops.yml`, `mise run export`
  against the old AWX, review, then `mise run check` against Ascender.

## Goal: migrate the old AWX

Kyle's existing AWX was configured entirely by hand: logging, templates,
projects, SAML, schedules and more. Losing it would cost a lot of setup time.
The plan is to export it with `filetree_create` (`mise run export`), clean the
export into `config/<env>/`, and apply it to Ascender with `dispatch`.

- Export output is one file per object type (`flatten_output: true`) in
  `exports/<env>/`, which git ignores.
- Secrets come out as `$encrypted$` (credential inputs, SAML private key,
  passwords). They go in `config/<env>/secrets.sops.yml` as `vault_*` variables.
- Drop the old AWX's logging settings from the export; logging is owned by the
  deployment repo now (see "Ownership").
- `filetree_create` against AWX is untested. Ascender kept AWX's API, so it
  should work; it only reads.

The old repo `barstown/ansible-controller-config` (private, 2023) is superseded
by this one. It only managed users with `awx.awx`. Its tooling and its
single-use token pattern were carried over here.

## Design and why

- **Engine: `ctrliq.ascender` roles.** CIQ's fork of Red Hat's community
  `controller_configuration` roles, for Ascender's API. `dispatch` applies every
  `controller_*` variable in dependency order and skips undefined ones.
  Job templates use the variable `controller_templates`.
- **Do not use `redhat-cop/infra.aap_configuration`.** It needs AAP 2.5's
  platform gateway (`ansible.platform`), which neither AWX nor Ascender has.
- **Layout borrowed from `redhat-cop/aap_configuration_template`**, keeping
  only the `controller_*` files.
- **`include_vars` replaces, it does not merge.** `configure.yml` loads
  `config/all` then `config/<env>`; a variable in both is replaced by the env
  copy. Define each variable in one place.
- **Comment-only vars files are fine**; tested.
- **Secrets: SOPS with age, not Ansible Vault.** The repo is public, and a
  vault password can be brute-forced offline from a committed file; an age key
  cannot. `.sops.yaml` encrypts `config/<env>/secrets.sops.yml` to a
  post-quantum `age1pq1` recipient used only by this repo (not k8s-ceres').
  `community.sops.load_vars` loads it; `configure.yml`'s `include_vars` must
  keep `ignore_files: [secrets.sops.yml]`, or it loads the encrypted values as
  plain strings. The `vault_*` variable prefix is kept as a "secret" marker.
- **Tokens:** `playbooks/tasks/` logs in, creates a single-use write token,
  and always deletes it. The login comes from `CONTROLLER_USERNAME` (default
  `admin`) and `CONTROLLER_PASSWORD`, else a `pause` prompt (`raw = true` on
  the mise tasks passes the terminal through). The admin password is owned by
  k8s-ceres, so Kyle keeps it out of `secrets.sops.yml`;
  `vault_controller_username`/`vault_controller_password` there would take
  precedence. `CONTROLLER_OAUTH_TOKEN` skips the login. The token and prompt
  tasks set `check_mode: false` so `--check` runs still authenticate.
- **Versions:** `ctrliq.ascender` is versioned with Ascender (25.7.3 for 25.7.3).
  Keep `collections/requirements.yml` on the version the operator deploys.
  Renovate opens its PR normally; Kyle leaves it open until the operator
  upgrade, then moves both together.
- **Removing objects (`object_diff`) is deliberately not set up.** If added,
  scope it to organizations this repo owns.

## Ownership: deployment repo vs this repo

Settings the Kubernetes deployment sets through the operator's `extra_settings`
are read-only in the API ("set manually in a settings file"). Never put them in
`controller_settings`:

- `ASCENDER_URL_BASE`, `CSRF_TRUSTED_ORIGINS`
- `LOG_AGGREGATOR_ENABLED`, `LOG_AGGREGATOR_TYPE`, `LOG_AGGREGATOR_PROTOCOL`,
  `LOG_AGGREGATOR_HOST`, `LOG_AGGREGATOR_LOGGERS`

Rule of thumb: settings tied to how the cluster runs or reaches Ascender stay in
the deployment repo; everything inside the app lives here.

## Related repos

`~/git/k8s-ceres` (Kyle's home cluster, Flux GitOps) deploys Ascender in
`kubernetes/apps/ascender/`:

- One HelmRelease, `ascender`, installs the `ascender-operator` chart 25.7.3
  (HelmRepository `https://ctrliq.github.io/ascender-operator`; no OCI chart).
  The chart's `extraDeploy` value creates the `Ascender` resource, because the
  chart's own `AWX.*` values still create the legacy `AWX` kind.
- No image pins: each operator image deploys the Ascender release of its own
  number (`DEFAULT_AWX_VERSION`), and CIQ requires them to match.
- Database: CNPG cluster `ascender-postgres` on PostgreSQL 19 (CIQ targets 18;
  it works).
- Runs under the cluster's `restricted` Pod Security level thanks to
  `restricted_security_context: true`. Upstream AWX Operator cannot do this
  (ansible/awx-operator#1826, still open).
- Admin login `admin`; the password is in that repo's SOPS secret. Do not open
  `kubernetes/apps/ascender/ascender/app/secret.sops.yaml` without Kyle's
  express permission.
- Logging (branch `feat/ascender-logging`, prepared, not yet committed at the
  time of writing): `LOG_AGGREGATOR_TYPE 'splunk'` to the in-cluster VictoriaLogs
  Splunk endpoint, loggers `activity_stream`, `job_events`, `system_tracking`,
  `job_lifecycle`. The generic HTTP type cannot work: Ascender percent-encodes
  the URL query string, garbling VictoriaLogs' `_msg_field`/`_time_field`.
- Its README has the upgrade checklist for Ascender 26.

## Coming: Ascender 26 (Go rewrite)

CIQ's WIP operator PR ctrliq/ascender-operator#78 deploys 26.0.0 as two Go
images (`ascender-web`, `ascender-task`), upgraded in place through the same
`Ascender` resource and database. Relevant here:

- `extra_settings` only applies settings the app registers; Django settings
  such as `CSRF_TRUSTED_ORIGINS` are skipped.
- The rsyslog sidecar goes away; containers ship logs themselves.
- Re-check `ctrliq.ascender` compatibility and the collection version when 26
  ships. No release date is published.

## Ideas discussed, not started

- **Galaxy Proxy** (`ghcr.io/ctrliq/ascender-galaxy-proxy`): one Deployment,
  ConfigMap and cache volume; fits bjw-s `app-template` in k8s-ceres. Use from
  Ascender via a Galaxy credential ending in `/api/`, ordered before Galaxy.
- **Ledger**: web, parser and a MySQL-type DB (`ledger-db`). Ascender has a
  `LOG_AGGREGATOR_TYPE` of `ledger`. k8s-ceres' mariadb-operator is disabled.
- **React**: CIQ's name for EDA, via upstream `eda-server-operator`.
- None are deployable by the Ascender operator.

## Work context (not this repo)

Kyle may use the same pattern at work, where each app has its own repo. The
agreed model: one repo holds both the Helm/Skaffold deployment and this kind of
Ansible config, with separate pipelines and credentials per half and
CODEOWNERS per directory. Kyle's team owns the platform, SSO, orgs, teams and
its own org; other teams each get an org (multi-tenant) and own its contents.
Points raised: scope any pruning to owned orgs; keep tenant orgs to a minimal
shell; one container group and namespace per tenant for isolation; platform
backups are disaster recovery only.

## Working with Kyle

- Prepare files for review in the IDE. Never commit, never override commit
  signing, and never stage or otherwise change the git index; Kyle stages while
  reviewing. Branches are fine; create them with `--no-track`.
- Never read or decrypt secrets (vault files, SOPS files, tokens, env dumps).
  Ask first if a value seems needed.
- Don't run playbooks against a live Ascender or AWX without asking; Kyle
  applies changes himself. Offline checks (lint, syntax, `--check` with a
  placeholder token) are fine.
- When Kyle asks for a command, give just the command.
- Don't put secret-derived details (real hostnames, IPs) in files, commits or
  PRs.

## Tooling notes

- `.mise/config.toml` is untrusted until Kyle runs `mise trust`. In an
  untrusted directory the mise `python3` shim errors, so use `/usr/bin/python3`
  or a scratch virtualenv for one-off scripts.
- Run `ansible-lint --offline` so it does not install into the repo.
- `name[prefix]` (opt-in) only applies in task files. Playbook task names must
  start with an uppercase letter (`name[casing]`) and take no prefix.
