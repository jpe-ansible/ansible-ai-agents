# `hermes_runtime`

Installs a checksum-verified Hermes Agent release, enforces the tagged checkout,
verifies the installed CLI version, reinstalls when the runtime virtualenv's Python
differs from the Python minor pinned in the checkout's `pm/lock.json`, manages plugins,
and deploys gateway and dashboard systemd units. The install entry point publishes `hermes_runtime_venv`, the virtualenv upstream PM selects for the
service `HERMES_HOME`. Run the role with privilege escalation. The target must
support the upstream installer and systemd.

## Inputs

| Variable | Type | Required | Description |
| --- | --- | --- | --- |
| `hermes_runtime_version` | string | no | Bare release version; defaults to `0.22.5`. |
| `hermes_runtime_repo_url` | string | no | Upstream source repository URL. |
| `hermes_runtime_installer_url` | string | no | Immutable installer URL for the selected release. |
| `hermes_runtime_installer_sha256` | string | no | Installer checksum; defaults to the source release pin. |
| `hermes_runtime_installer_path` | path | no | Download destination for the installer. |
| `hermes_runtime_install_dir` | path | no | Source checkout path. |
| `hermes_runtime_bin` | path | no | Installed Hermes CLI path. |
| `hermes_runtime_user` | string | yes | Service account. |
| `hermes_runtime_group` | string | yes | Service group. |
| `hermes_runtime_uid` | integer | yes | UID used for user-session ordering. |
| `hermes_runtime_hermes_home` | path | yes | Working directory and `HERMES_HOME`. |
| `hermes_runtime_plugins` | list | no | Plugin definitions; defaults to `[]`. |
| `hermes_runtime_plugin_homes` | list of paths | no | Homes that receive each listed plugin; defaults to `[hermes_runtime_hermes_home]`. |
| `hermes_runtime_plugin_controller_cache_dir` | path | no | Controller directory for fetched plugin archives; defaults to `~/.cache/hermes-runtime/plugins`. |
| `hermes_runtime_environment_file` | path | yes | Optional environment file loaded by both units. |
| `hermes_runtime_dashboard_web_dist` | path | no | Dashboard web asset directory. |
| `hermes_runtime_dashboard_host` | string | yes | Dashboard bind host. |
| `hermes_runtime_dashboard_port` | integer | yes | Dashboard port. |
| `hermes_runtime_gateway_cmd` | string | yes | Gateway command. |
| `hermes_runtime_unit_restart_interval_sec` | integer | yes | systemd start-limit interval. |
| `hermes_runtime_unit_restart_burst` | integer | yes | systemd start-limit burst. |
| `hermes_runtime_restart` | string | yes | systemd restart policy. |
| `hermes_runtime_restart_sec` | string | yes | Delay before a restart. |
| `hermes_runtime_systemd_unit_dir` | path | no | Unit directory used by default unit paths. |
| `hermes_runtime_gateway_unit_path` | path | no | Gateway unit destination. |
| `hermes_runtime_dashboard_unit_path` | path | no | Dashboard unit destination; empty deploys and starts no dashboard. |
| `hermes_runtime_gateway_restart_handler` | string | no | Handler notified when the gateway unit changes. |
| `hermes_runtime_dashboard_restart_handler` | string | no | Handler notified when the dashboard unit changes. |
| `hermes_runtime_unit_on_failure` | string | no | Optional `OnFailure` unit for both services; defaults to empty. |
| `hermes_runtime_gateway_environment` | list of `{name, value}` | no | Additional gateway `Environment` entries; defaults to empty. |
| `hermes_runtime_dashboard_environment` | list of `{name, value}` | no | Additional dashboard `Environment` entries; defaults to empty. |
| `hermes_runtime_gateway_after_user_manager` | boolean | no | Order the gateway after the user's systemd manager; defaults to false. |

Each plugin has a directory `name` and exactly one source. Archives require a
SHA-256 checksum and the path to the plugin directory inside the extracted
archive. The controller fetches each archive once into
`hermes_runtime_plugin_controller_cache_dir`, extracts only that directory, and
copies it to each managed host. `src` points to a directory already present on
the managed host.
Optional Python requirements must be pinned with `==`. They install into the
Hermes virtual environment PM selects (`hermes_runtime_venv`) with the managed `uv` at `/root/.hermes/bin/uv`, the
path the upstream installer creates.

```yaml
hermes_runtime_plugins:
  - name: langfuse
    archive_url: https://codeload.github.com/NousResearch/hermes-official-plugins/tar.gz/<40-character-commit-sha>
    archive_sha256: <sha256-of-tarball>
    archive_subdir: hermes-official-plugins-<commit-sha>/langfuse
    requirements:
      - langfuse==4.15.2
  - name: local-bridge
    src: /opt/hermes/plugins/local-bridge
hermes_runtime_plugin_homes:
  - /var/lib/example.com/.hermes
  - /var/lib/example.com/.hermes/profiles/reviewer
```

The role manages only the listed plugin directories and removes stale files
inside those directories. It leaves other plugins in each home untouched.
Python bytecode (`__pycache__` and `*.pyc`) inside a plugin directory is not
managed, so the running gateway can write it. Check mode still fetches and
extracts archives into the controller cache, so a check run proves the
controller path. The controller tasks never escalate, even when the inventory
sets `ansible_become`. Archive plugins are not deployed in a check-mode run.

## Usage

```yaml
- name: Install Hermes runtime
  hosts: agents
  become: true
  roles:
    - role: dryvist.ai_agents.hermes_runtime
      vars:
        hermes_runtime_user: hermes
        hermes_runtime_group: hermes
        hermes_runtime_uid: 1001
        hermes_runtime_hermes_home: /var/lib/example.com/.hermes
        hermes_runtime_environment_file: /var/lib/example.com/.hermes/.env
        hermes_runtime_dashboard_host: example.com
        hermes_runtime_dashboard_port: 8080
        hermes_runtime_gateway_cmd: /usr/local/bin/hermes gateway run --replace
        hermes_runtime_unit_restart_interval_sec: 300
        hermes_runtime_unit_restart_burst: 5
        hermes_runtime_restart: always
        hermes_runtime_restart_sec: 5s
```

## Installation

The default role call runs installation, plugin deployment, and unit deployment
in that order. For a phased deployment, call `install`, run consumer-owned
patches, configuration, or prechecks, call `plugins`, then call `units`:

```yaml
- name: Install Hermes runtime
  ansible.builtin.include_role:
    name: dryvist.ai_agents.hermes_runtime
    tasks_from: install

# Run consumer-owned patch, configuration, and precheck tasks here.

- name: Install Hermes plugins
  ansible.builtin.include_role:
    name: dryvist.ai_agents.hermes_runtime
    tasks_from: plugins

- name: Deploy Hermes runtime units
  ansible.builtin.include_role:
    name: dryvist.ai_agents.hermes_runtime
    tasks_from: units
```

With `hermes_runtime_plugins: []`, the plugin entry point makes no changes. Each
`include_role` entry point also loads the role's handlers into the play.

## Installation change state

The `install` entry point registers `hermes_runtime_checkout` for the tag pin. The
task is skipped when the installed release already matches, so the variable then
carries no `before` or `after`. Consumers test `hermes_runtime_checkout is changed`
and never read those fields.
