# Docker + GHCR + Tailscale OAuth + Portainer Deployment Pattern

Use this pattern to containerize a static site, push an image to GitHub Container Registry, and deploy it to a private server through Tailscale and the Portainer API.

This assumes:

- The app can be built into static files.
- GitHub Actions builds and pushes the Docker image.
- The deploy runner joins the tailnet with Tailscale OAuth.
- Portainer runs on the target server and manages the Docker stack.
- Public SSH is not used.

## Files to Add

Add these files to the repo:

```text
Dockerfile
.dockerignore
nginx.conf
docker-compose.yml
docker-compose.prod.yml
docker-compose.portainer.yml
.env.example
.github/workflows/deploy.yml
```

## Dockerfile

For a Hugo static site:

```dockerfile
FROM ghcr.io/gohugoio/hugo:v0.157.0 AS build

WORKDIR /src

COPY . .
RUN hugo --gc --minify

FROM nginx:1.29-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /src/public/ /usr/share/nginx/html/

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -qO- http://127.0.0.1/ >/dev/null || exit 1
```

For another framework, replace the build stage with that framework's build command, then copy the generated static output into `/usr/share/nginx/html/`.

Examples:

- Vite/React output: `dist/`
- Next static export output: `out/`
- Astro output: `dist/`
- Hugo output: `public/`

## .dockerignore

```text
.git
.github
.idea
.vscode
public
dist
out
resources/_gen
.hugo_build.lock
node_modules
tmp-*
*.log
.env
.env.*
!.env.example
Dockerfile
docker-compose*.yml
README.md
```

Adjust build-output folders for the framework.

## nginx.conf

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    include /etc/nginx/mime.types;

    location / {
        try_files $uri $uri/ /404.html;
    }

    location ~* \.(?:css|js|jpg|jpeg|gif|png|svg|ico|webp|avif|woff2?)$ {
        expires 30d;
        add_header Cache-Control "public, max-age=2592000, immutable";
        try_files $uri =404;
    }

    location = /robots.txt {
        try_files $uri =404;
    }

    location = /sitemap.xml {
        try_files $uri =404;
    }
}
```

For an SPA, change the root fallback to:

```nginx
try_files $uri $uri/ /index.html;
```

## docker-compose.yml

Use the default compose file for development. It should require only Docker and provide hot reload.

For Hugo:

```yaml
services:
  web:
    image: ghcr.io/gohugoio/hugo:v0.157.0
    command:
      - server
      - --bind=0.0.0.0
      - --port=1313
      - --baseURL=http://localhost:${APP_DEV_PORT:-1313}/
      - --buildDrafts
      - --buildFuture
      - --disableFastRender
      - --renderToMemory
      - --gc
    working_dir: /src
    volumes:
      - .:/src
    ports:
      - "${APP_DEV_PORT:-1313}:1313"
```

For Node-based apps, use the project runtime image and command instead:

```yaml
services:
  web:
    image: node:22-alpine
    command: sh -c "npm install && npm run dev -- --host 0.0.0.0"
    working_dir: /app
    volumes:
      - .:/app
      - node_modules:/app/node_modules
    ports:
      - "${APP_DEV_PORT:-5173}:5173"

volumes:
  node_modules:
```

## docker-compose.prod.yml

Use this for local production-style testing:

```yaml
services:
  web:
    build:
      context: .
    image: app-name:local
    ports:
      - "${APP_HTTP_PORT:-8080}:80"
    restart: unless-stopped
```

Run it with:

```bash
docker compose -f docker-compose.prod.yml up --build
```

## docker-compose.portainer.yml

This is the stack file sent to Portainer:

```yaml
services:
  web:
    image: ${APP_IMAGE:-ghcr.io/OWNER/REPO:latest}
    pull_policy: always
    container_name: app-name-web
    ports:
      - "${APP_HTTP_PORT:-8080}:80"
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1/"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 10s
```

Replace:

- `OWNER/REPO`
- `app-name-web`
- `APP_HTTP_PORT`
- `APP_IMAGE`

## .env.example

```text
APP_DEV_PORT=1313
APP_HTTP_PORT=8080
```

Use project-specific names if helpful, for example `BIBB_DEV_PORT` and `BIBB_HTTP_PORT`.

## GitHub Actions Workflow

Create `.github/workflows/deploy.yml`:

```yaml
name: Build and Deploy

on:
  push:
    branches:
      - main
      - master
  workflow_dispatch:

concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: true

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push:
    name: Build and push image
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      image-digest: ${{ steps.build.outputs.digest }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v4
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@v6
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=raw,value=latest,enable={{is_default_branch}}
            type=sha,prefix=sha-

      - name: Build and push
        id: build
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    name: Deploy through Tailscale and Portainer
    runs-on: ubuntu-latest
    needs: build-and-push
    if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/master'
    permissions:
      contents: read

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Connect to tailnet
        uses: tailscale/github-action@v4
        with:
          oauth-client-id: ${{ secrets.TS_OAUTH_CLIENT_ID }}
          oauth-secret: ${{ secrets.TS_OAUTH_SECRET }}
          tags: ${{ secrets.TS_OAUTH_TAGS }}
          ping: ${{ secrets.TAILSCALE_DEPLOY_TARGET }}
          version: latest

      - name: Redeploy Portainer stack
        env:
          PORTAINER_URL: ${{ secrets.PORTAINER_URL }}
          PORTAINER_API_KEY: ${{ secrets.PORTAINER_API_KEY }}
          PORTAINER_STACK_ID: ${{ secrets.PORTAINER_STACK_ID }}
          PORTAINER_ENDPOINT_ID: ${{ secrets.PORTAINER_ENDPOINT_ID }}
          PORTAINER_CA_CERT: ${{ secrets.PORTAINER_CA_CERT }}
          PORTAINER_SKIP_TLS_VERIFY: ${{ vars.PORTAINER_SKIP_TLS_VERIFY }}
          APP_HTTP_PORT: ${{ vars.APP_HTTP_PORT }}
        run: |
          set -euo pipefail

          for name in PORTAINER_URL PORTAINER_API_KEY PORTAINER_STACK_ID PORTAINER_ENDPOINT_ID; do
            if [ -z "${!name:-}" ]; then
              echo "::error::$name is not configured"
              exit 1
            fi
          done

          stack_file="$(cat docker-compose.portainer.yml)"

          stack_env_json='[]'
          if [ -n "${APP_HTTP_PORT:-}" ]; then
            stack_env_json="$(jq -n --arg name APP_HTTP_PORT --arg value "$APP_HTTP_PORT" '[{name: $name, value: $value}]')"
          fi

          jq -n \
            --arg stackFileContent "$stack_file" \
            --argjson env "$stack_env_json" \
            '{stackFileContent: $stackFileContent, env: $env, pullImage: true, prune: false}' \
            > /tmp/portainer-stack-update.json

          curl_tls_args=()
          if [ -n "${PORTAINER_CA_CERT:-}" ]; then
            printf '%s\n' "$PORTAINER_CA_CERT" > /tmp/portainer-ca.crt
            curl_tls_args+=(--cacert /tmp/portainer-ca.crt)
          elif [ "${PORTAINER_SKIP_TLS_VERIFY:-false}" = "true" ]; then
            curl_tls_args+=(--insecure)
          fi

          curl --fail-with-body --silent --show-error \
            --request PUT \
            --url "${PORTAINER_URL%/}/api/stacks/${PORTAINER_STACK_ID}?endpointId=${PORTAINER_ENDPOINT_ID}" \
            --header "X-API-KEY: ${PORTAINER_API_KEY}" \
            --header "Content-Type: application/json" \
            "${curl_tls_args[@]}" \
            --data @/tmp/portainer-stack-update.json
```

## Required GitHub Secrets

```text
TS_OAUTH_CLIENT_ID
TS_OAUTH_SECRET
TS_OAUTH_TAGS
TAILSCALE_DEPLOY_TARGET
PORTAINER_URL
PORTAINER_API_KEY
PORTAINER_STACK_ID
PORTAINER_ENDPOINT_ID
```

Optional secret:

```text
PORTAINER_CA_CERT
```

Use `PORTAINER_CA_CERT` when Portainer uses a private/self-signed certificate. Paste the PEM certificate contents, including:

```text
-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----
```

Do not paste a private key.

## Optional GitHub Variables

```text
APP_HTTP_PORT
PORTAINER_SKIP_TLS_VERIFY
```

Use `APP_HTTP_PORT` to override the host port published by the Portainer stack.

Use `PORTAINER_SKIP_TLS_VERIFY=true` only as a temporary staging fallback. It adds `--insecure` to curl and disables TLS verification.

## Tailscale OAuth Setup

Create a Tailscale OAuth client that can create ephemeral auth keys for the tag used by the runner.

Recommended:

```text
TS_OAUTH_TAGS=tag:ci
```

In Tailscale ACLs, allow that tag to reach only the deployment target and Portainer port.

Example intent:

```json
{
  "acls": [
    {
      "action": "accept",
      "src": ["tag:ci"],
      "dst": ["tag:server:9443"]
    }
  ]
}
```

Use the actual tags and ports for the environment.

## Portainer Setup

Portainer needs:

- A stack already created or an ID for the stack being updated.
- The environment/endpoint ID for the Docker environment that owns the stack.
- Permission to pull the GHCR image.

To find the endpoint ID:

- Open Portainer.
- Go to Environments.
- Click the target environment.
- Read the numeric ID from the URL.

If using the API:

```bash
curl -k \
  -H "X-API-KEY: YOUR_PORTAINER_API_KEY" \
  https://YOUR_PORTAINER_URL/api/endpoints
```

## Portainer TLS Notes

If curl fails with:

```text
SSL certificate problem: self-signed certificate
```

Add the PEM certificate to GitHub secret `PORTAINER_CA_CERT`.

If curl fails with:

```text
no alternative certificate subject name matches target host name
```

The certificate is trusted, but it was issued for a different hostname. Fix `PORTAINER_URL` to use a hostname listed in the certificate SAN, or reissue the cert with the correct SAN.

Inspect a cert:

```bash
openssl x509 -in cert.pem -noout -subject -ext subjectAltName
```

The `PORTAINER_URL` host must match one of the `DNS:` or `IP Address:` entries.

## Local Validation

Run:

```bash
docker compose config
docker compose -f docker-compose.prod.yml config
docker compose -f docker-compose.portainer.yml config
```

For Hugo:

```bash
hugo --gc --minify
```

If Docker is running locally:

```bash
docker compose up
docker compose -f docker-compose.prod.yml up --build
```

## Security Checklist

- No hardcoded server IPs in workflow files.
- No hardcoded Portainer API keys.
- No Tailscale auth keys or OAuth secrets in the repo.
- Use GitHub Secrets for credentials.
- Use GitHub Variables for non-secret deployment knobs.
- Restrict workflow permissions.
- Restrict Tailscale ACLs for the CI tag.
- Prefer `PORTAINER_CA_CERT` over `PORTAINER_SKIP_TLS_VERIFY`.
- Ensure Portainer can pull from GHCR.
- Consider pinning GitHub Actions by SHA for stricter supply-chain control.