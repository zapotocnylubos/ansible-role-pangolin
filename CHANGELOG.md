# Changelog

## 1.5.1 (2026-12-21)

- A published port that is not a port from 1 to 65535, or one published twice over the same protocol (a raw
  resource's on the host port of HTTP or HTTPS, or the integration API's on loopback, say), is refused before anything
  is written, with the ports named. Docker used to refuse it only when the stack started. `pangolin_http_port` and
  `pangolin_https_port` are host ports alone: one given as an address and a port, such as `127.0.0.1:8080`, is now
  refused; set `pangolin_bind_address` instead.

## 1.5.0 (2026-12-21)

- `pangolin_public_https_port`, the HTTPS port people reach the dashboard on, `443` by default. Set to another port, it
  is carried by the dashboard's address: `app.dashboard_url` and the API's allowed origin in Pangolin's configuration,
  and the dashboard's HTTP to HTTPS redirect, so links in Pangolin's emails and the dashboard's own calls to its API
  lead to that port. A host that publishes HTTPS on another `pangolin_https_port`, such as 8443, which people reach
  directly, sets it to that port; its links pointed at 443 before. A host behind a front or a router people reach on
  443 leaves it. The upgrade changes nothing on a running host until it is set; setting it recreates the stack once.

## 1.4.0 (2026-12-20)

- Traefik and Pangolin run as uid 1000, the node user of Pangolin's image, on read-only file systems; Traefik loses
  `NET_BIND_SERVICE`, which it no longer needs. On the upgrade the role stops both after its checks, takes the dump,
  hands the volumes `pangolin`, `letsencrypt` and `traefik-plugins` to uid 1000, and starts them again: HTTPS, the
  dashboard and the integration API are away for tens of seconds, until Pangolin reports healthy, while Gerbil and the
  WireGuard tunnels keep running. Rolling back to 1.3 needs the files handed back to root first, as the README shows.
- Pangolin's `logs` directory is in memory: with `app.save_logs`, its log files last until the container stops or restarts.
- A volume of the stack's name that Compose did not make for it is refused.
- A change to Traefik's files recreates Traefik alone, Gerbil and its tunnels untouched; before, it recreated the
  whole stack. `traefik.yml` is readable by all, inside the stack's directory, which only root enters.
- An empty `pangolin_http_port` publishes no HTTP port, as an empty `pangolin_https_port` publishes no HTTPS one.

## 1.3.0 (2026-12-20)

- Upgrading changes nothing on a running host until `pangolin_integration_api` is set: config.yml and the compose file
  render as before. Turning it on recreates Pangolin once, for its config and the loopback port.
- Managed from code: with `pangolin_integration_api` and a root `pangolin_api_key`, the role creates the organization
  (`pangolin_org_id`), makes a site for every inventory host with `pangolin_site: true`, with a Newt ID and secret
  derived from `pangolin_site_secret`, and applies each site's `pangolin_site_resources` as a blueprint when the
  declaration changes or Pangolin's name, domain, sign-in or targets differ from it. Sites and HTTP resources the
  inventory does not declare are removed, also in an organization that already had them; raw TCP and UDP resources are
  left alone. A site made with another Newt ID is made again. Check mode reports all of it, and says so when the API is
  not published yet.
- Resources are created with Pangolin's sign-in on unless they turn it off: a blueprint without `auth` would leave it
  off.
- `tasks_from: site` runs Newt on a site's host: as nobody, read-only, its ID and secret in a Compose secret, on the
  Docker networks of the containers it reaches, healthy once its tunnel is up. Newt stays idle once the server ends its
  tunnel, as when the server makes its site again, so a site's run recreates it when it holds no tunnel.
- The integration API is published on the host's loopback only.
- Molecule's `managed` scenario makes a root key as the UI does, then a site whose Newt tunnels a resource to a stub
  app, and checks drift in the UI undone, a site made by hand removed, the declared site made again with the derived
  Newt ID, an undeclared resource removed, and a wrong key refused.

## 1.2.0 (2026-12-18)

- An empty `pangolin_https_port` publishes no HTTPS port, for a front on the stack's network that reaches Traefik
  there; 80 and the WireGuard ports stay published.
- `pangolin_network_ipam` sets the network's address plan, for example to leave addresses free for a container with a
  fixed one. The role refuses to change the plan of a network that exists, before anything stops.
- README: sharing 443 behind a router that passes TLS through, with Traefik trusting the PROXY protocol from its
  address alone.

## 1.1.0 (2026-12-18)

- The stack is deployed by the compose_app role: a dump of Pangolin's database before every change, kept in
  `/var/backups/compose-app/pangolin/`, the health wait, and a check that only Gerbil publishes on every address.
- Pangolin's configuration and Traefik's secrets move to `/etc/compose-app/<project>/`; the old `secrets` directory is
  removed. A changed secret or Traefik file recreates the whole stack, Gerbil too, which drops the WireGuard tunnels
  for a moment; before, only Traefik restarted.
- `pangolin_remove_orphans` is gone: containers the compose file no longer lists are always removed.

## 1.0.4 (2026-12-18)

- Docs: Docker from the docker role.

## 1.0.3 (2026-12-18)

- Docs: the ports to declare on a host firewall that also filters Docker, such as the baseline role's.

## 1.0.2 (2026-12-17)

- Build: Renovate proposes every pinned version (images, Badger, collections, tools) as a pull request that CI tests.
- Build: CI and releases run on Ubuntu 24.04, the platform the role lists, with Python 3.13 from uv.
- Docs: the README no longer repeats versions that go stale.

## 1.0.1 (2026-12-17)

- Security: Traefik reads its routes from Pangolin with a bearer token, so the config with every backend and header
  value is no longer readable by anything that reaches Pangolin's internal port. traefik.yml is now root-only.
- Fix: a non-default WireGuard or clients port is published to the port Gerbil listens on, and `clients_start_port`
  is written to config.yml.
- Fix: required values fail at the start of the run instead of as an unhealthy service; booleans and ports given as
  strings reach config.yml with the right type.
- Fix: a `$` in a Traefik variable or a Gerbil flag reaches the container instead of being substituted by Compose.
- Fix: a secret removed from `pangolin_traefik_secrets` is removed from the host.
- Fix: check mode works on a new host.
- New: `pangolin_network_name` and `pangolin_remove_orphans`, for moving an existing install.
- Docs: multiple domains without losing one, a consistent backup with a restore, and migrating from the installer's
  bind-mount layout.

## 1.0.0 (2026-12-17)

- Run Pangolin 1.28.3, Gerbil 1.6.0 and Traefik 3.7.21 with the Badger plugin v1.8.0 on Docker Compose.
- Let's Encrypt over HTTP or a DNS challenge, raw TCP and UDP resources, and overrides for every config file.
- Hardened containers, the server secret mounted as a root-only Compose secret, and healthchecks that test outcomes.
- Molecule test that runs the stack on a real Docker and requests the dashboard through Traefik.
