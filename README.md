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
- Deployed by [`zapotocnylubos.compose_app`](https://github.com/zapotocnylubos/ansible-role-compose-app), the same way as every other stack on the host: a dump of Pangolin's database before every change,
  a wait until every service is healthy, and a check that only Gerbil, the front door, publishes on every address.
- Raw TCP and UDP resources by listing their ports.
- Safe to run again: a second run changes nothing.

## Requirements

- Debian or Ubuntu with **Docker Engine and the Compose plugin** already installed
  (for example with [`zapotocnylubos.docker`](https://github.com/zapotocnylubos/ansible-role-docker)).
- A DNS record pointing your dashboard host name (and your resources' names) at the server.
- Open ports: `80/tcp`, `443/tcp`, `51820/udp`, `21820/udp`.

## Install

Add the role and the collections it uses to your `requirements.yml`:

```yaml
roles:
  - name: zapotocnylubos.pangolin
    src: git+https://github.com/zapotocnylubos/ansible-role-pangolin.git
    version: v1.2.0
  - name: zapotocnylubos.compose_app
    src: git+https://github.com/zapotocnylubos/ansible-role-compose-app.git
    version: v1.0.0

collections:
  - name: community.docker
    version: ">=3.8.0"
  - name: community.general
    version: ">=7.0.0"
```

CI tests the role with the collection versions in this repository's [`requirements.yml`](requirements.yml).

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
| `pangolin_domains`                      | one, `domain1`                | Every base domain. See the recipe before changing it.     |
| `pangolin_flags`                        | invite-only sign-up           | Pangolin's `flags` section.                               |
| `pangolin_raw_tcp_ports` / `_udp_ports` | `[]`                          | Ports for raw TCP and UDP resources.                      |
| `pangolin_bind_address`                 | every address                 | Publish the ports on one address only.                    |
| `pangolin_https_port`                   | `443`                         | The host port for HTTPS; empty publishes none.            |
| `pangolin_network_ipam`                 | Docker's choice               | The network's address plan, as Compose's `ipam.config`.   |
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

**A host firewall.** Docker publishes these ports past an ordinary host firewall. With [`zapotocnylubos.baseline`](https://github.com/zapotocnylubos/ansible-role-baseline), which filters that path
too, declare them, or they are dropped:

```yaml
baseline_firewall_open:
  - port: 80
  - port: 443
  - port: 51820
    proto: udp
  - port: 21820
    proto: udp
```

Add each raw TCP and UDP resource port the same way.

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

**More than one base domain.** The dictionary replaces the default, so list `domain1` too. Pangolin deletes a domain
whose key disappears from its config, and its resources lose their domain, so never rename or drop a key in use:

```yaml
pangolin_domains:
  domain1:
    base_domain: example.com
  domain2:
    base_domain: example.org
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

**Sharing 443 with other services**, behind a router that passes TLS through by server name, such as
[`zapotocnylubos.sni_router`](https://github.com/zapotocnylubos/ansible-role-sni-router). Traefik is reached on the
stack's network, `pangolin`, as `pangolin-gerbil-1:443` (it shares Gerbil's network namespace), and ends TLS itself as before.
To keep the client's address, the router sends it by the PROXY protocol from a fixed address of its own, which Traefik
trusts alone: the containers of local sites share this network and must not be able to claim another address.

```yaml
pangolin_https_port: ""                  # Gerbil no longer publishes 443; 80 and the WireGuard ports stay
pangolin_network_ipam:                   # Docker hands out the lower half; the upper is free for fixed addresses
  - subnet: 172.30.0.0/24
    ip_range: 172.30.0.0/25
pangolin_traefik_config_overrides:
  entryPoints:
    websecure:
      proxyProtocol:
        trustedIPs:
          - 172.30.0.200/32              # the router's address on this network
```

and on the router, the route without names (or `names` for your domains), `backend: pangolin-gerbil-1:443` with
`proxy_protocol: true`, and the network `pangolin` with `ipv4_address: 172.30.0.200`. Set the address plan when the
network is first created: Docker cannot change it on a network in use, and the role refuses to try.

**Backends with self-signed certificates.** Traefik verifies HTTPS backends by default. To proxy to one that serves a
self-signed certificate:

```yaml
pangolin_traefik_insecure_skip_verify: true
```

## Upgrading and rolling back

Every version is pinned in [`defaults/main.yml`](defaults/main.yml). [Renovate](https://docs.renovatebot.com/)
(`renovate.json`) proposes each update as a pull request, and CI tests it before you merge; install the Renovate
GitHub app on the repository to turn it on. To upgrade a deployment, change the pins (or update the role) and run the
playbook. Rolling back is putting the previous pins back.

A Pangolin upgrade migrates its database, which a rollback does not undo. So before every change of the running stack
the role dumps the database volume to `/var/backups/compose-app/pangolin/`, keeping the newest three. To restore one,
stop Pangolin, empty the volume and unpack the dump into it (as root, with the default project name):

```sh
cd /srv/pangolin
docker compose stop pangolin
zstd -dc /var/backups/compose-app/pangolin/20261218T120000.000000000Z.zst \
  | docker run --rm -i -v pangolin_pangolin:/data alpine sh -c 'find /data -mindepth 1 -delete && tar -x -C /data'
docker compose start pangolin
```

The dump is taken while Pangolin runs. For a copy you can rely on before a major upgrade, also take one with Pangolin
stopped:

```sh
docker compose stop pangolin
docker run --rm -v pangolin_pangolin:/data -v "$PWD":/backup alpine \
  tar czf /backup/pangolin-db-$(date +%F).tar.gz -C /data .
docker compose start pangolin
```

## Moving an existing install to the role

The role keeps its state in three named volumes of the project `pangolin_project_name`:

| Volume        | Mounted at                         | Holds                     |
| ------------- | ---------------------------------- | ------------------------- |
| `pangolin`    | `/app/config/db` in Pangolin       | the database              |
| `letsencrypt` | `/letsencrypt` in Traefik          | the certificates          |
| `gerbil`      | `/var/config` in Gerbil            | Gerbil's WireGuard key    |

**If your install already uses these volumes at these paths**, with the same project name, the role picks them up:

1. Back up as above, and copy `config/config.yml` somewhere safe.
2. Put `server.secret` from it into Vault, and your domains and flags into the variables. Keep every domain key.
3. If containers of local sites join your current network, set `pangolin_network_name` to its name.
4. Run the playbook. It replaces `compose.yml` and the Traefik files, and removes any other container of the
   project, such as a Newt or CrowdSec you added by hand.
5. Delete the old `config/config.yml`: it holds the secret in a world-readable file.

**If your install keeps its state in bind mounts under `./config`**, as Pangolin's installer does, stop it and copy
the state into the volumes before the first run:

```sh
cd /srv/pangolin
docker compose down
for v in pangolin letsencrypt gerbil; do docker volume create "pangolin_$v"; done
docker run --rm -v "$PWD/config":/old:ro -v pangolin_pangolin:/db -v pangolin_letsencrypt:/le \
  -v pangolin_gerbil:/gerbil alpine sh -c 'cp -a /old/db/. /db/ && cp -a /old/letsencrypt/. /le/ && cp -a /old/key /gerbil/'
```

Then follow the steps above. Check that the dashboard asks you to sign in, not for a setup token: a setup token means
Pangolin found no database.

## Design choices

- **Traefik shares Gerbil's network namespace**, as upstream does, so Gerbil publishes every port. Restart the stack with
  `docker compose up -d --force-recreate`, not `docker compose restart`: that restarts Traefik while Gerbil is still
  down, and Traefik stays stopped.
- **Gerbil keeps only `NET_ADMIN`.** The role loads the `wireguard` kernel module on the host, so the container needs no
  `SYS_MODULE`. Set `pangolin_load_wireguard_module: false` if you manage that yourself.
- **Traefik reads its routes with a token.** Without `traefik.config_token`, Pangolin serves that config, with every
  backend and header value, to anything that reaches its internal port. The role derives the token from the server
  secret, or takes `pangolin_traefik_config_token`.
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
