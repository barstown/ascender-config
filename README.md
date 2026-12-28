# ascender-config

Configuration as code for Ascender: settings, authentication, organizations,
teams, credentials, projects, inventories, templates and schedules. The
Kubernetes deployment lives elsewhere; this repository only talks to the
Ascender API.

The work is done by the roles in the `ctrliq.ascender` collection. Its
`dispatch` role applies every `controller_*` variable it finds, in dependency
order, and skips any that is not defined.

## Layout

| Path | Contents |
| --- | --- |
| `config/all/` | Objects every environment shares |
| `config/<env>/` | One environment's objects, one file per variable |
| `config/<env>/secrets.sops.yml` | SOPS-encrypted `vault_*` variables the other files refer to |
| `inventory/<env>.yml` | The instance to configure: `controller_hostname`, `ascender_environment` |
| `playbooks/configure.yml` | Loads `config/all`, then `config/<env>`, and runs `dispatch` |
| `playbooks/export.yml` | Exports a running instance with `filetree_create` into `exports/<env>/` |

A variable defined in both `config/all` and `config/<env>` is replaced, not
merged, so define each variable in one place only.

## Setup

```bash
mise trust && mise install      # Python, uv, sops, age and the virtualenv
mise run deps                   # ctrliq.ascender and community.sops into ./collections
cp config/home/secrets.sops.yml.example config/home/secrets.sops.yml
sops encrypt --in-place config/home/secrets.sops.yml
sops edit config/home/secrets.sops.yml
```

Secrets are encrypted with [SOPS](https://getsops.io) to the age recipient in
`.sops.yaml`. Decrypting needs the matching private key in
`~/.config/sops/age/keys.txt` (`SOPS_AGE_KEY_FILE`). To add a recipient, add
it to `.sops.yaml` and run `sops updatekeys` on each secrets file.

Set `controller_hostname` in `inventory/home.yml`.

## Running

```bash
mise run check                  # --check --diff against inventory/home.yml
mise run configure              # apply
mise run configure work         # another environment: inventory/work.yml, config/work/
mise run lint                   # ansible-lint, plus a check that every secrets.sops.yml is encrypted
```

### Logging in

Each run logs in, creates a single-use write token, and deletes it at the
end. The admin login belongs to the Kubernetes deployment, so it is not kept
here: pass it in the environment instead.

```bash
export CONTROLLER_USERNAME=admin          # the default when unset
export CONTROLLER_PASSWORD=...            # leave unset to be prompted
mise run check
```

Without `CONTROLLER_PASSWORD`, `mise run check`, `configure` and `export` ask
for the password. Set `CONTROLLER_OAUTH_TOKEN` instead, for example in CI, to
skip the login. A `vault_controller_username` and `vault_controller_password`
in `secrets.sops.yml` take precedence over the environment, for an account
this repository owns.

## Bootstrapping from an existing instance

1. `mise run export`, with the inventory pointing at the existing AWX or
   Ascender. Nothing on the instance is changed.
2. Review `exports/<env>/`. Credential secrets, private keys and passwords
   come out as `$encrypted$`: move them into `secrets.sops.yml` as `vault_*`
   variables and refer to those.
3. Remove settings the deployment owns (see below), then move each file into
   `config/<env>/`.
4. `mise run check` against the new instance, then `mise run configure`.

`exports/` is ignored by git.

## Ownership

- **Deployment-owned settings stay out of this repository.** Settings the
  Kubernetes deployment sets through `extra_settings`, such as
  `ASCENDER_URL_BASE`, `CSRF_TRUSTED_ORIGINS` and the `LOG_AGGREGATOR_*`
  settings, are read-only in the API.
- **Removing objects is not set up.** The `object_diff` role can remove
  objects the files do not declare. If you add it, scope it to the
  organizations this repository owns, so it never touches another tenant's
  objects.

## Versions

`ctrliq.ascender` is versioned with Ascender. Keep
`collections/requirements.yml` on the version the operator deploys. Renovate
asks for approval on the Dependency Dashboard before opening that PR.
