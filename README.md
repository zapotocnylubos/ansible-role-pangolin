# Ansible role: Pangolin

[![CI](https://github.com/zapotocnylubos/ansible-role-pangolin/actions/workflows/ci.yml/badge.svg)](https://github.com/zapotocnylubos/ansible-role-pangolin/actions/workflows/ci.yml)

Runs a self-hosted [Pangolin](https://github.com/fosrl/pangolin), the tunneled reverse proxy, on one server:
**Pangolin**, **Gerbil** (WireGuard) and **Traefik** (HTTPS), with Docker Compose.

You set three values; the role writes the configuration, starts the stack and waits until every service is healthy.

## What you get

- Pinned, current images, tested together in CI on every change.
- Let's Encrypt certificates, over HTTP or a DNS challenge.
- Containers hardened: every capability dropped except the few each one needs, and `no-new-privileges`.
- The server secret kept out of the Compose file and readable by root only.
- Raw TCP and UDP resources by listing their ports.
- Safe to run again: a second run changes nothing.

## Requirements

- Debian or Ubuntu with **Docker Engine and the Compose plugin** already installed
  (for example with [`geerlingguy.docker`](https://github.com/geerlingguy/ansible-role-docker)).
- A DNS record pointing your dashboard host name (and your resources' names) at the server.
- Open ports: `80/tcp`, `443/tcp`, `51820/udp`, `21820/udp`.

## Install

Add the role and the collections it uses to your `requirements.yml`:

```yaml
roles:
  - name: zapotocnylubos.pangolin
    src: git+https://github.com/zapotocnylubos/ansible-role-pangolin.git
    version: v1.0.0

collections:
  - name: community.docker
  - name: community.general
```

```sh
ansible-galaxy install -r requirements.yml
```

## Quick start

```yaml
# playbook.yml
- name: Run Pangolin
  hosts: proxy
  become: true
  roles:
    - zapotocnylubos.pangolin
```

```yaml
# host_vars/proxy.yml
pangolin_base_domain: example.com            # resources are served under this
pangolin_dashboard_domain: pangolin.example.com
pangolin_acme_email: admin@example.com
pangolin_server_secret: "{{ vault_pangolin_server_secret }}"
```

Keep the secret in Ansible Vault (`openssl rand -hex 32` makes a good one):

```sh
ansible-vault encrypt_string "$(openssl rand -hex 32)" --name vault_pangolin_server_secret
```

Run the playbook, then open `https://pangolin.example.com`. The first-run setup token is in Pangolin's log:

```sh
docker compose --project-directory /srv/pangolin logs pangolin | grep -A1 'SETUP TOKEN'
```

## Options

The ones you are most likely to change. Every option, with its default, is in
[`defaults/main.yml`](defaults/main.yml) and described in [`meta/argument_specs.yml`](meta/argument_specs.yml).

| Variable                                | Default                       | What it does                                              |
| --------------------------------------- | ----------------------------- | --------------------------------------------------------- |
| `pangolin_base_domain`                  | required                      | The domain your resources live under.                     |
| `pangolin_dashboard_domain`             | `pangolin.<base domain>`      | The dashboard's host name.                                |
| `pangolin_server_secret`                | required                      | Pangolin's server secret. Keep it in Vault.               |
| `pangolin_acme_email`                   | required                      | Where Let's Encrypt sends expiry notices.                 |
| `pangolin_dir`                          | `/srv/pangolin`               | Where the stack lives on the server.                      |
| `pangolin_image` and friends            | current releases              | The pinned images. Change one to upgrade or roll back.    |
| `pangolin_domains`                      | one, `domain1`                | Extra base domains. Never rename a key that is in use.    |
| `pangolin_flags`                        | invite-only sign-up           | Pangolin's `flags` section.                               |
| `pangolin_raw_tcp_ports` / `_udp_ports` | `[]`                          | Ports for raw TCP and UDP resources.                      |
| `pangolin_bind_address`                 | every address                 | Publish the ports on one address only.                    |
| `pangolin_acme_dns_provider`            | HTTP challenge                | A Traefik DNS provider, for wildcard certificates.        |
| `pangolin_config_overrides`             | `{}`                          | Anything else for `config.yml`, merged in.                |
| `pangolin_traefik_config_overrides`     | `{}`                          | Anything else for `traefik.yml`, merged in.               |

## Recipes

**Raw TCP or UDP resources.** List the ports; each becomes a Traefik entry point named `tcp-<port>` or `udp-<port>`
that you pick when you create the resource:

```yaml
pangolin_raw_tcp_ports:
  - 25565
pangolin_raw_udp_ports:
  - 51821
```

**Wildcard certificates with Cloudflare.** The token is written to a root-only file and handed to Traefik as a secret:

```yaml
pangolin_acme_dns_provider: cloudflare
pangolin_traefik_secrets:
  cf_token: "{{ vault_cloudflare_dns_token }}"
pangolin_traefik_environment:
  CF_DNS_API_TOKEN_FILE: /run/secrets/cf_token
pangolin_domains:
  domain1:
    base_domain: example.com
    prefer_wildcard_cert: true
```

**Email.** Anything Pangolin's `config.yml` accepts goes in the overrides:

```yaml
pangolin_config_overrides:
  email:
    smtp_host: smtp.example.com
    smtp_port: 587
    smtp_user: pangolin@example.com
    smtp_pass: "{{ vault_smtp_password }}"
    no_reply: pangolin@example.com
```

**Backends with self-signed certificates.** Traefik verifies HTTPS backends by default. To proxy to one that serves a
self-signed certificate:

```yaml
pangolin_traefik_insecure_skip_verify: true
```

## Upgrading and rolling back

Change the image pins and run the playbook. Rolling back is putting the previous pins back.

A Pangolin upgrade migrates its database, which a rollback does not undo. Back up the `pangolin_pangolin` volume
before you upgrade Pangolin itself:

```sh
docker run --rm -v pangolin_pangolin:/data -v "$PWD":/backup alpine \
  tar czf /backup/pangolin-db-$(date +%F).tar.gz -C /data .
```

## Moving an existing install to the role

If you installed Pangolin by hand in `/srv/pangolin` with the project name `pangolin`, the role reuses your volumes
(the database, certificates and Gerbil's key), so nothing is lost:

1. Back up the database volume as above, and copy `config/config.yml` somewhere safe.
2. Copy `server.secret` from it into Vault, and your domains and flags into the variables.
3. Run the playbook. It replaces `compose.yml` and the Traefik files, and writes the configuration to
   `secrets/pangolin-config.yml`.
4. Delete the old `config/config.yml`: it holds the secret in a world-readable file.

## Design choices

- **Traefik shares Gerbil's network namespace**, as upstream does, so Gerbil publishes every port.
- **Gerbil keeps only `NET_ADMIN`.** The role loads the `wireguard` kernel module on the host, so the container needs no
  `SYS_MODULE`. Set `pangolin_load_wireguard_module: false` if you manage that yourself.
- **Traefik's dashboard API is off.** Upstream's `api.insecure` exposed it to every container on the network.
- **Health is checked by outcome:** Gerbil is healthy only once its WireGuard interface exists, and CI requests the
  dashboard through Traefik and Badger, which proves the plugin loaded.

## Development

```sh
bin/setup                   # the pinned tools in .venv, and the collections
.venv/bin/yamllint .
.venv/bin/ansible-lint
.venv/bin/molecule test     # runs the role against this machine: use a throwaway VM
```

CI runs the same on every push, including Molecule against a real Docker on the runner.

## License

[MIT](LICENSE)
