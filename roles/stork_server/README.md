# git_cgallagher.isc.stork_server

Installs and configures the [ISC Stork](https://stork.readthedocs.io/)
server, either on a host from ISC's packages or in Kubernetes as a
single-replica Deployment. It can also bootstrap a local PostgreSQL, and it
replaces the `admin`/`admin` bootstrap password (a new one is required).

## Requirements

- **PostgreSQL ≥ 10 with `pgcrypto`**: local (`stork_server_db_install_local: true`)
  or external (RDS, CloudNativePG, …). For an external server, create the
  database, user and extension first.
- Kubernetes mode: `kubernetes.core` plus `pip install kubernetes` on the
  control node, and a Stork server image. ISC publishes none, so build
  `docker/Dockerfile.stork-server` from this collection.

Stork keeps all of its state in PostgreSQL, so its availability is the
database's. Run one server against an HA database rather than several
servers.

## Role Variables

Every variable is documented in [defaults/main.yml](defaults/main.yml) and
validated by [meta/argument_specs.yml](meta/argument_specs.yml) when the role
starts (`ansible-doc -t role git_cgallagher.isc.stork_server` lists them). The
main ones:

| Variable | Default | Description |
|---|---|---|
| `stork_server_deploy_mode` | `package` | `package` or `kubernetes` |
| `stork_server_version` | `""` | Pin, e.g. `2.6.1`. Empty installs the latest, but never upgrades an installed server ([Upgrading](#upgrading)). |
| `stork_server_rest_host` / `_port` | `0.0.0.0` / `8080` | REST API and UI listener |
| `stork_server_tls` | `{}` | `{cert, key, ca}` for HTTPS (and mutual TLS with `ca`) |
| `stork_server_enable_metrics` | `false` | `/metrics` has **no authentication**; firewall it |
| `stork_server_extra_env` | `{}` | Any other `STORK_*` setting, e.g. OIDC |
| `stork_server_db_install_local` | `true` | Install PostgreSQL here and create role, database and pgcrypto |
| `stork_server_db_host` / `_port` / `_name` / `_user` | `localhost` / `5432` / `stork` / `stork` | Database |
| `stork_server_db_password` | `""` | **Required.** Vault it. |
| `stork_server_db_sslmode` | `disable` locally, else `require` | |
| `stork_server_admin_password` | `""` | **Required.** Replaces the `admin`/`admin` bootstrap password. Stork's default policy needs 12+ characters with upper and lower case letters, a digit and a special character or space. A refused password fails the run with Stork's reason. |
| `stork_server_allow_bootstrap_admin` | `false` | `true` skips that requirement and leaves `admin`/`admin` in place. Only when the password is changed some other way. |
| `stork_server_k8s_image` | `""` | **Required** in Kubernetes mode |
| `stork_server_k8s_namespace` | `stork` | Created unless `stork_server_k8s_create_namespace: false` |
| `stork_server_k8s_service_type` | `ClusterIP` | |
| `stork_server_k8s_api_url` | `""` | **Required** in Kubernetes mode: URL the control node uses for the password rotation |
| `stork_server_k8s_api_validate_certs` / `_ca_path` | `true` / `""` | Verify that URL's certificate (the rotation sends the admin passwords); `_ca_path` for a private CA |
| `stork_server_k8s_state` | `present` | `absent` removes everything |

## Upgrading

> **Security:** Stork 0.1.0 to 2.6.0 can leak confidential information to
> anyone who can reach the server's REST port, without a login
> ([CVE-2026-112196](https://kb.isc.org/docs/cve-2026-112196), High). There is
> no workaround. Run **2.6.1**, or **2.4.3** on the 2.4 line.

- **Package mode:** set `stork_server_version` to the new version and run the
  role again; it upgrades the package and restarts the server. With an empty
  `stork_server_version` the role installs the latest version on a new host
  but leaves an installed server at the version it has.
- **Kubernetes mode:** rebuild the image from `docker/Dockerfile.stork-server`
  with the new `STORK_VERSION`, push it under a new tag and set
  `stork_server_k8s_image` to it.

The server listens on every interface by default (`stork_server_rest_host`).
Allow its port only from the Kea hosts and the people who use the UI.

## Dependencies

`git_cgallagher.isc.stork_repository`, included automatically in package
mode.

## Example Playbook

```yaml
- hosts: stork_server
  become: true
  roles:
    - role: git_cgallagher.isc.stork_server
      vars:
        stork_server_version: "2.6.1"
        stork_server_db_password: "{{ vault_stork_db_password }}"
        stork_server_admin_password: "{{ vault_stork_admin_password }}"
```

A complete inventory is in [`examples/stork_server/package`](../../examples/stork_server/package/).

## License

MIT

## Author Information

Chris Gallagher ([@git-cgallagher](https://github.com/git-cgallagher))
