# vps-deployment-demo

Minimal Flask app showing how to deploy a Docker container to a VPS with GitHub Actions and Traefik.

## Run locally

```bash
docker compose up --build
```

Open http://localhost.

## Deploy

On every push to `main`, the workflow builds a multi-arch image, pushes it to `ghcr.io/marcinbator/vps-deployment-demo:latest`, then connects to the VPS over SSH and runs `docker compose pull && docker compose up -d` in `~/test-app`.

On the VPS, `~/test-app` holds `compose-prod.yaml` (saved as `compose.yaml`) and a `.env` file (see `.env.example`). Traefik serves the app over HTTPS with a Let's Encrypt certificate.

Required repo secrets: `SSH_HOST`, `SSH_USER`, `SSH_KEY`.
