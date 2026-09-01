# Changelog

## 2026-09-01

- Pinned the relay and pairing sidecar to reviewed upstream revision
  `571c190` instead of following the moving `main` tag.
- Documented the backup-first update and rollback procedure.
- Audited the live deployment before upgrade: PostgreSQL, Git, Redis, and
  container-state backups were verified before replacing either Buzz process.
- Deployed revision `571c190` to `buzz.nutrified.pl`; automatic database
  migrations completed and both the relay and pairing sidecar became healthy
  without restarts, errors, or warnings.
- Verified public liveness/readiness, the main relay's NIP-42 `AUTH` challenge,
  the pairing relay's auth-free WebSocket handshake, and an authenticated R2
  write/read/delete cycle with cleanup.
- Recorded that the legacy origin is no longer listed by the current Coolify
  control plane; the running application remains recoverable from its server
  Compose state and the verified pre-upgrade backup.

## 2026-08-13

- Added the official ephemeral `buzz-pair-relay` sidecar required for NIP-AB
  mobile device pairing.
- Advertised `wss://<relay-domain>/pair` through the main relay's NIP-11
  metadata.
- Added an exact, high-priority Traefik `/pair` route to the auth-free sidecar
  while keeping its port private.
- Added deployment validation and operator documentation for the pairing path.
- Documented the Coolify label-interpolation setting required for the Traefik
  route to expand `BUZZ_DOMAIN` instead of treating it as literal text.

## 2026-07-30

- Added a Git-backed Coolify Compose deployment for Buzz Relay.
- Switched Buzz to Block's official moving `main` image with
  `pull_policy: always`, allowing updates through a normal Coolify redeploy.
- Added the Buzz Desktop CORS fix for macOS, Windows, and Linux Tauri origins.
- Added first-run ownership initialization for the persistent Git volume.
- Replaced the invalid `curl` relay healthcheck with the upstream Bash
  `/dev/tcp` readiness probe.
- Kept all state in named volumes and all secrets outside Git.
- Removed GitHub Actions update automation so deployment and updates do not
  depend on Actions minutes or organization workflow-write permissions.
- Renamed the Compose file to `/docker-compose.yaml`, matching Coolify's
  default Git Compose location.
- Deployed the stack to the Nutrified Coolify production environment at
  `buzz.nutrified.pl`, with DNS-only Cloudflare routing, managed TLS, and
  persistent production storage.
- Enabled the Cloudflare proxy for `buzz.nutrified.pl`, excluded the relay from
  the zone-wide website redirect, and enforced per-hostname Strict TLS to the
  Coolify origin while preserving WebSocket and Buzz Desktop CORS traffic.
- Created a dedicated private Cloudflare R2 bucket for Buzz media and object
  storage.
- Replaced the in-stack MinIO dependency with configurable external
  S3-compatible storage, defaulting to Cloudflare R2's `auto` signing region
  and path-style addressing.
