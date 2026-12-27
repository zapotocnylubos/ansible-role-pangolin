# Ansible role: Pangolin

[![CI](https://github.com/zapotocnylubos/ansible-role-pangolin/actions/workflows/ci.yml/badge.svg)](https://github.com/zapotocnylubos/ansible-role-pangolin/actions/workflows/ci.yml)

Runs a self-hosted [Pangolin](https://github.com/fosrl/pangolin), the tunneled reverse proxy, on one server:
**Pangolin**, **Gerbil** (WireGuard) and **Traefik** (HTTPS), with Docker Compose.

You set three values; the role writes the configuration, starts the stack and waits until every service is healthy.

## What you get

- Pinned, current images, tested together in CI on every change.
- Let's Encrypt certificates, over HTTP or a DNS challenge.
- Containers hardened: Traefik and Pangolin run as an unprivileged user on read-only file systems, every capability
  is dropped except the one Gerbil needs, and `no-new-privileges`.
- The server secret kept out of the Compose file and readable by root only.
- Deployed by [`zapotocnylubos.compose_app`](https://github.com/zapotocnylubos/ansible-role-compose-app), the same way as every other stack on the host: a dump of Pangolin's database before every change,
  a wait until every service is healthy, and a check that only Gerbil, the front door, publishes on every address.
- Raw TCP and UDP resources by listing their ports.
- **Managed from code, if you want it:** the organization, its sites and their public resources declared in the
  inventory and kept so through Pangolin's integration API, and on each site's host its Newt connector. One API key,
  made once in the UI, is the only click. See [Managed from code](#managed-from-code).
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
    version: v1.6.3
  - name: zapotocnylubos.compose_app
    src: git+https://github.com/zapotocnylubos/ansible-role-compose-app.git
    version: v1.0.3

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
[`defaults/main.yml`](defaults/main.yml) and described in [`meta/argument_specs.yml`](meta/argument_specs.yml). The stack
lives in `/srv/pangolin`, a site's in `/srv/pangolin-site`, and the role pins the versions in
[`vars/main.yml`](vars/main.yml).

| Variable                                | Default                       | What it does                                              |
| --------------------------------------- | ----------------------------- | --------------------------------------------------------- |
| `pangolin_base_domain`                  | required                      | The domain your resources live under.                     |
| `pangolin_dashboard_domain`             | `pangolin.<base domain>`      | The dashboard's host name.                                |
| `pangolin_server_secret`                | required                      | Pangolin's server secret. Keep it in Vault.               |
| `pangolin_acme_email`                   | required                      | Where Let's Encrypt sends expiry notices.                 |
| `pangolin_domains`                      | one, `domain1`                | Every base domain. See the recipe before changing it.     |
| `pangolin_raw_tcp_ports` / `_udp_ports` | `[]`                          | Ports for raw TCP and UDP resources.                      |
| `pangolin_bind_address`                 | every address                 | Publish the ports on one address only.                    |
| `pangolin_http_port`                    | `80`                          | The host port for HTTP; empty publishes none.             |
| `pangolin_https_port`                   | `443`                         | The host port for HTTPS; empty publishes none, for a front on 443. |
| `pangolin_public_https_port`            | `443`                         | The HTTPS port people reach the dashboard on: set it to `pangolin_https_port` when people reach that other port directly. Another port than 443 is part of the dashboard's address, in its links, its API's allowed origin and its HTTP redirect; people reach it, and each resource, at `https://<name>:<port>`, and a resource's own HTTP redirect, Pangolin's, still goes to 443. |
| `pangolin_network_ipam`                 | Docker's choice               | The network's address plan, as Compose's `ipam.config`.   |
| `pangolin_acme_dns_provider`            | HTTP challenge                | A Traefik DNS provider, for wildcard certificates.        |
| `pangolin_config_overrides`             | `{}`                          | Anything else for `config.yml`, merged in.                |
| `pangolin_traefik_config_overrides`     | `{}`                          | Anything else for `traefik.yml`, merged in.               |
| `pangolin_integration_api`              | `false`                       | The integration API, on the host's loopback only.         |
| `pangolin_integration_port`             | `3003`                        | Its loopback port.                                        |
| `pangolin_api_key`                      | `""`                          | A root API key, `<id>.<secret>`: with it the role manages the organization, sites and resources. In Vault. |
| `pangolin_org_id`                       | required with the key         | The organization; created when missing.                   |
| `pangolin_org_name`, `_subnet`, `_utility_subnet` | the ID, Pangolin's own | What the organization is created with.                 |
| `pangolin_site_secret`                  | required with sites           | Every site's Newt ID and secret are derived from it. In Vault. |
| `pangolin_sites_group`                  | `all`                         | The group whose hosts with `pangolin_site: true` are the sites. |

On a site's host, with `tasks_from: site`:

| Variable                                | Default                       | What it does                                              |
| --------------------------------------- | ----------------------------- | --------------------------------------------------------- |
| `pangolin_site`                         | `false`                       | This host is a site; the server makes it.                 |
| `pangolin_site_name`                    | the inventory name            | Its name in Pangolin.                                     |
| `pangolin_site_endpoint`                | required                      | The server's URL, `https://<pangolin_dashboard_domain>`, with `:<pangolin_public_https_port>` when that is not 443. |
| `pangolin_site_resources`               | `{}`                          | The public resources it serves, as a blueprint's `public-resources`. |
| `pangolin_site_networks`                | `[]`                          | The Docker networks of the containers they reach.         |
| `pangolin_site_extra_hosts`             | `{}`                          | Extra host names for Newt, `{name: address}`.             |

## Managed from code

Sites and public resources live in Pangolin's database, which the UI edits. With the integration API turned on and a
root API key, the role keeps them as the inventory declares instead: each site's host says what it serves, the server
makes it so, and Git has the history.

| Part | Declared | The role |
| --- | --- | --- |
| The organization | `pangolin_org_id` | creates it when missing |
| Sites | `pangolin_site: true` on a host | makes each, with a Newt ID and secret derived from `pangolin_site_secret`, so neither is stored; removes every other site |
| HTTP resources | `pangolin_site_resources` on the site's host | applies them as a blueprint when the declaration changes, or when Pangolin's name, domain, sign-in or targets differ from it, as after a change in the UI; removes every other HTTP resource |
| Newt | the same host, with `tasks_from: site` | runs it, with the derived ID and secret, on the Docker networks of the containers it reaches |

**The one click: a root API key.** Pangolin makes API keys only in its UI. Under **Server Admin > API Keys**, create
one with every permission, and keep `<id>.<secret>` in Vault. From then on the role needs no UI.

```yaml
# group_vars/all.yml: the server and every site derive the same Newt IDs and secrets from it
pangolin_site_secret: "{{ vault_pangolin_site_secret }}"   # openssl rand -hex 32
```

```yaml
# host_vars/proxy.yml: the server, as in the quick start, and
pangolin_integration_api: true
pangolin_api_key: "{{ vault_pangolin_api_key }}"
pangolin_org_id: example
```

```yaml
# host_vars/apps.yml: a site, and what it serves
pangolin_site: true
pangolin_site_endpoint: https://pangolin.example.com
pangolin_site_networks:
  - name: notify                     # the stack of the container below
pangolin_site_resources:
  notify:                            # its key in Pangolin, lowercase letters, digits and dashes
    name: Notify
    protocol: http
    full-domain: notify.example.com
    auth:
      sso-enabled: false             # the app signs people in itself
    targets:
      - hostname: notify-ntfy-1      # the container, on a network Newt joins
        port: 8080
        method: http
```

```yaml
# playbook.yml: the server first, which makes the site; then the site's stacks, then Newt
- name: Pangolin
  hosts: proxy
  become: true
  roles:
    - zapotocnylubos.pangolin

- name: Apps
  hosts: apps
  become: true
  tasks:
    - name: Run Newt
      ansible.builtin.include_role:
        name: zapotocnylubos.pangolin
        tasks_from: site
```

Each resource is an HTTP resource with the fields of a blueprint's
[`public-resources`](https://docs.pangolin.net/manage/blueprints); the role adds each target's `site`. Raw TCP and UDP
resources are not the role's: it neither declares nor removes them.

**Pangolin's sign-in is on unless a resource turns it off.** A blueprint without `auth` makes a resource anyone reaches;
the role sends `sso-enabled: true` for every resource that does not say otherwise.

**The organization is the inventory's.** Pointing `pangolin_org_id` at an organization that already has sites or HTTP
resources adopts it: whatever the inventory does not declare is removed, sites included, on the first run. Run
`--check` first; it lists what would go. A blueprint creates and updates, never removes, which is why the role removes
those itself. An inventory declaring no site or no resource, while the organization has some, is refused: that is
more likely a lost variable file than a decision. A site whose Newt ID is not the derived one, made by hand or before
`pangolin_site_secret` changed, is made again, and its resources' targets with it.

**The server before its sites.** When the server removes a site, to make it again with the derived Newt ID, its Newt
stays running but idle. A site's run recreates Newt when it holds no tunnel, so the playbook applies the server first,
as in the example above, and the sites after.

**What is compared.** A run applies the resources when their declaration differs from the one it last applied, which
it remembers in `/srv/pangolin/.resources-applied`, or when the name, domain, sign-in or targets Pangolin lists differ
from it. A change in the UI to anything else, such as a target's method, stays until the declaration next changes.

**The integration API** is published on the host's loopback only (`pangolin_integration_port`, 3003), and Traefik
routes nothing to it. Containers on the stack's network reach it too, as they reach Pangolin itself; every call needs
the key.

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

**Email, flags, logs.** Anything Pangolin's `config.yml` accepts goes in the overrides:

```yaml
pangolin_config_overrides:
  email:
    smtp_host: smtp.example.com
    smtp_port: 587
    smtp_user: pangolin@example.com
    smtp_pass: "{{ vault_smtp_password }}"
    no_reply: pangolin@example.com
  flags:
    disable_user_create_org: true      # the other flags keep the role's values
  app:
    log_level: debug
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
network is first created: Docker cannot change it on a network in use, and the role refuses to try. A front that also
takes port 80 reaches Traefik as `pangolin-gerbil-1:80`, with `pangolin_http_port: ""`; the HTTP challenge needs port
80 to reach Traefik one way or the other.

**Backends with self-signed certificates.** Traefik verifies HTTPS backends by default. To proxy to one that serves a
self-signed certificate:

```yaml
pangolin_traefik_config_overrides:
  serversTransport:
    insecureSkipVerify: true
```

## Upgrading and rolling back

Every version is pinned in [`vars/main.yml`](vars/main.yml). [Renovate](https://docs.renovatebot.com/)
(`renovate.json`) proposes each update as a pull request, and CI tests it before you merge; install the Renovate
GitHub app on the repository to turn it on. To upgrade a deployment, install the role's new
release and run the playbook. Rolling back is installing the previous one.

A Pangolin upgrade migrates its database, which a rollback does not undo. So before every change of the running stack
the role dumps the database volume to `/var/backups/compose-app/pangolin/`, keeping the newest three. To restore one,
stop Pangolin, empty the volume and unpack the dump into it, handing its files to Pangolin's user, so a dump taken
before 1.4 works too (as root):

```sh
cd /srv/pangolin
docker compose stop pangolin
zstd -dc /var/backups/compose-app/pangolin/20261218T120000.000000000Z.zst \
  | docker run --rm -i -v pangolin_pangolin:/data alpine sh -c 'find /data -mindepth 1 -delete && tar -x -C /data && chown -R 1000:1000 /data'
docker compose start pangolin
```

Traefik and Pangolin run as uid 1000, and the volumes they write to, `pangolin`, `letsencrypt` and `traefik-plugins`,
belong to it. A run that finds a file there of another owner, as on the upgrade from 1.3, which ran them as root, stops
Traefik and Pangolin after its checks, takes the dump, hands the files over and starts them again, which takes as long
as Pangolin needs to report healthy; Gerbil and its tunnels keep running, unless the release also brings a new Gerbil,
which drops the tunnels for a moment. When such files turn up under Traefik and
Pangolin already running as uid 1000, as after files copied in by hand, the deploy is forced to take the dump and hand
them over, and that recreates Gerbil too, dropping the tunnels for a moment.

Rolling back to 1.3 needs the files handed back to root first, since its Traefik and Pangolin run with no capability
to read another user's files. As root, then apply the role at v1.3.0:

```sh
cd /srv/pangolin
docker compose stop traefik pangolin
for v in pangolin letsencrypt traefik-plugins; do
  chown -R 0:0 "$(docker volume inspect --format '{{.Mountpoint}}' "pangolin_$v")"
done
```

Upgrading again needs nothing more. Back on 1.3, a dump restores as above with `chown -R 0:0 /data` in place of
`chown -R 1000:1000 /data`: 1.3's Pangolin, root without any capability, cannot write files of uid 1000.

The dump is taken while Pangolin runs. For a copy you can rely on before a major upgrade, also take one with Pangolin
stopped:

```sh
docker compose stop pangolin
docker run --rm -v pangolin_pangolin:/data -v "$PWD":/backup alpine \
  tar czf /backup/pangolin-db-$(date +%F).tar.gz -C /data .
docker compose start pangolin
```

## Moving an existing install to the role

The role keeps its state in three named volumes of the Compose project `pangolin`, and its files in `/srv/pangolin`:

| Volume        | Mounted at                         | Holds                     |
| ------------- | ---------------------------------- | ------------------------- |
| `pangolin`    | `/app/config/db` in Pangolin       | the database              |
| `letsencrypt` | `/letsencrypt` in Traefik          | the certificates          |
| `gerbil`      | `/var/config` in Gerbil            | Gerbil's WireGuard key    |

**If your install already uses these volumes at these paths**, in a project named `pangolin`, the role picks them up:

1. Back up as above, and copy `config/config.yml` somewhere safe.
2. Put `server.secret` from it into Vault, and your domains and flags into the variables. Keep every domain key.
3. If it is not in `/srv/pangolin`, or its network is not named `pangolin`, detach the containers of other stacks from its
   network, run `docker compose down` in its directory, and move that to `/srv/pangolin`. Attach the containers to the
   network `pangolin` after the run.
4. Run the playbook. It replaces `compose.yml` and the Traefik files, and removes any other container of the
   project, such as a Newt or CrowdSec you added by hand.
5. Delete the old `config/config.yml`: it holds the secret in a world-readable file.

**If your install keeps its state in bind mounts under `./config`**, as Pangolin's installer does, stop it and copy
the state into the volumes before the first run:

```sh
cd /srv/pangolin
docker compose down
for v in pangolin letsencrypt gerbil; do docker volume create --label com.docker.compose.project=pangolin --label "com.docker.compose.volume=$v" "pangolin_$v"; done
docker run --rm -v "$PWD/config":/old:ro -v pangolin_pangolin:/db -v pangolin_letsencrypt:/le \
  -v pangolin_gerbil:/gerbil alpine sh -c 'cp -a /old/db/. /db/ && cp -a /old/letsencrypt/. /le/ && cp -a /old/key /gerbil/'
```

Then follow the steps above. Check that the dashboard asks you to sign in, not for a setup token: a setup token means
Pangolin found no database.

## Design choices

- **Traefik shares Gerbil's network namespace**, as upstream does, so Gerbil publishes every port. Restart the stack with
  `docker compose up -d --force-recreate`, not `docker compose restart`: that restarts Traefik while Gerbil is still
  down, and Traefik stays stopped. When Gerbil crashes, that network goes with it: Traefik's health check notices within
  10 seconds and ends Traefik, which Docker starts again in the new one.
- **A certificate whose DNS record came late** is retried only after a long while: Traefik does not soon retry an
  HTTP challenge that failed. Once the record resolves, restart Traefik alone, which leaves Gerbil and the tunnels
  running: `docker compose --project-directory /srv/pangolin restart traefik`.
- **A change to Traefik's files recreates Traefik alone**: their hash is a label on it. Gerbil and the WireGuard tunnels
  keep running. A changed secret, Pangolin's configuration or one of Traefik's, recreates the whole stack.
- **Traefik and Pangolin run as uid 1000**, the node user of Pangolin's image; Traefik as the same user, since Pangolin
  reads its `acme.json`, which Traefik keeps at mode 0600. Traefik binds 80 and 443 without `NET_BIND_SERVICE`: Docker
  lets any process of a container's own network bind low ports. Pangolin's `logs` directory is in memory, so with
  `app.save_logs` its log files last until the container stops or restarts; `docker compose logs` keeps them as usual.
- **Gerbil runs as root, with only `NET_ADMIN`.** WireGuard and its firewall rules need that capability, which Docker
  gives a non-root process only in its bounding set, and neither Gerbil nor `ip` and `iptables` in its image carry it as
  a file capability. The role loads the `wireguard` kernel module on the host, so the container needs no
  `SYS_MODULE`.
- **Traefik reads its routes with a token.** Without `traefik.config_token`, Pangolin serves that config, with every
  backend and header value, to anything that reaches its internal port. The role derives the token from the server
  secret.
- **Traefik's dashboard API is off.** Upstream's `api.insecure` exposed it to every container on the network.
- **Health is checked by outcome:** Gerbil is healthy only once its WireGuard interface exists, and CI requests the
  dashboard through Traefik and Badger, which proves the plugin loaded.

## Development

```sh
bin/setup                   # the pinned tools in .venv, and the collections and roles
.venv/bin/yamllint .
.venv/bin/ansible-lint
.venv/bin/molecule test --all   # needs Docker
```

Molecule boots Debian 13 containers with systemd and Docker inside, loads WireGuard from the machine's own kernel
modules, applies the role in check mode, for real, again to see it change nothing, and in check mode once more. CI runs
the same on every push, in two scenarios.

`default` tests, with [Pebble](https://github.com/letsencrypt/pebble), Let's Encrypt's test CA, beside the host:

- every service healthy, the Badger plugin loaded, Gerbil short of no capability and listening on the tunnel ports it
  publishes;
- Pangolin refusing Traefik's config without the token, a `$` reaching Traefik's environment, HTTP redirecting to
  HTTPS, and the dashboard and the API answering through Traefik;
- the dashboard's certificate issued over the HTTP challenge and trusted without `--insecure`, then renewed by Traefik
  from a short-lived profile and still served;
- the first run as above: the dashboard asking for the initial setup, the README's command printing the setup token,
  the server admin made with it, and the dashboard signed in;
- Pangolin's configuration readable by root only on the host;
- Traefik and Pangolin running as uid 1000 on read-only file systems, their volumes theirs, Gerbil as root;
- the README's `restart traefik`, which leaves Gerbil running while HTTPS answers again;
- a crash of Gerbil, after which HTTPS answers again on its own;
- a change to Traefik's files recreating Traefik alone;
- a dump of the database before a change to the running stack;
- a file of root's in a volume of the running stack handed over, which recreates Gerbil too;
- the README's restore, run as written on the newest dump: a later change to the database gone, Pangolin healthy;
- an empty WireGuard port and a public HTTPS port out of range refused, and so are a published port out of range or
  not a number and a port published twice over one protocol; an empty HTTP port publishing none while HTTPS still
  answers;
- HTTPS on port 8443 with `pangolin_public_https_port: 8443`: the HTTP redirect, the API's allowed origin and a password reset link carrying the port, and the
  link's page answering;
- HTTPS on 8443 reached on 443 through a forward, with the default public port: the same, carrying no port;
- every service past five health checks, each passed, none restarted or out of memory;
- a volume of the stack's name that Compose did not make, an option 1.6 removed and a stack kept in another directory,
  each refused before anything changed.

`managed` covers the role managing Pangolin, with the server and a site on one host: prepare makes a root API key the
way the UI does, with the setup token from the README's command, then:
- check mode on a server with no organization yet, and again once converged;
- the organization, and a site made with the Newt ID its host derives, whose Newt connects;
- a resource with Pangolin's sign-in off reaching a stub app through the tunnel, and one declared without `auth`
  asking for the sign-in;
- a browser on that resource: sent to the dashboard's sign-in page, signed in, sent back and let through to the app;
- the sign-in turned on in the UI turned off again, and a site made by hand removed;
- the declared site made again by hand with another Newt ID, made once more with the derived one, Newt started again by
  the site's next run, and its resource serving again;
- a raw TCP resource made by hand on the raw TCP port, reached through the tunnel, and left alone by the role;
- a resource the site no longer declares removed, while the other still serves;
- a wrong key refused before anything changes;
- idempotence;
- the upgrade from a managed install of the last release, which ran Traefik and Pangolin as root: the database, the
  certificates, the site and its resources kept, the files handed over, Gerbil of the same image not restarted; then the
  way back to it, as above, and the upgrade again;
- every service, Newt's too, past five health checks, each passed, none restarted or out of memory.

## License

[MIT](LICENSE)
