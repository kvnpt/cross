# cross

Eastern-Orthodox crossword puzzle generator. Static SPA, served by `nginx:alpine`.

- Live: <https://cross.kevinpaul.au>
- Container IP: `172.18.0.30` on `homelab`
- Caddy: reverse proxy to `172.18.0.30:80`

## Run

```bash
docker compose up -d
```

Files in `public/` are bind-mounted read-only — edit and refresh.
