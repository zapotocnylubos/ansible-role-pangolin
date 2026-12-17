# Changelog

## 1.0.0 (2026-12-17)

- Run Pangolin 1.28.3, Gerbil 1.6.0 and Traefik 3.7.21 with the Badger plugin v1.8.0 on Docker Compose.
- Let's Encrypt over HTTP or a DNS challenge, raw TCP and UDP resources, and overrides for every config file.
- Hardened containers, the server secret mounted as a root-only Compose secret, and healthchecks that test outcomes.
- Molecule test that runs the stack on a real Docker and requests the dashboard through Traefik.
