# Planned quickstart (not implemented)
Prerequisites: Git, Go (pinned by project), Node LTS (pinned), Docker Compose, authorized test media, optional test Jellyfin and OIDC issuer. No production credentials in agent sessions.
1. Copy `.env.example` to an ignored local file; configure lab providers and OIDC secret via local secret store. Do not commit it.
2. `docker compose config` then `docker compose up -d --build` once compose exists.
3. Visit configured HTTPS lab endpoint, sign in, browse fixture media, play/pause/seek, confirm resume after refresh.
4. Run `make check` for backend/frontend tests, build, integration and compose validation; `make e2e` for browser flows once implemented.
5. Run synthetic benchmark in lab; record machine/browser/network settings and raw result. Parked embedded browser checks only.
6. `docker compose down` retains named volume; backup before migrations; never use `-v` on real data.
Commands are intended contracts, not claims they currently work. No live deployment authorized.
