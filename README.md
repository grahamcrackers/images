# images

Docker base images published to [GitHub Container Registry](https://ghcr.io/grahamcrackers).

## Images

| Image | Base | Description |
|-------|------|-------------|
| `ghcr.io/grahamcrackers/node22-pnpm` | `node:22-alpine` | Node.js 22 LTS with pnpm pre-installed via corepack |
| `ghcr.io/grahamcrackers/node24-pnpm` | `node:24-alpine` | Node.js 24 with pnpm pre-installed via corepack |
| `ghcr.io/grahamcrackers/node26-pnpm` | `node:26-alpine` | Node.js 26 with pnpm pre-installed via corepack |

## Tags

Each image is published with two tags:

- `latest` — tracks the most recent build from `main`
- `sha-<commit>` — pinned to a specific commit for reproducible builds

## Usage

Pull an image:

```sh
docker pull ghcr.io/grahamcrackers/node22-pnpm:latest
docker pull ghcr.io/grahamcrackers/node24-pnpm:latest
docker pull ghcr.io/grahamcrackers/node26-pnpm:latest
```

Use as a base in your own Dockerfile:

```dockerfile
FROM ghcr.io/grahamcrackers/node22-pnpm:latest

WORKDIR /app
COPY pnpm-lock.yaml .
RUN pnpm fetch

COPY . .
RUN pnpm install --offline
RUN pnpm build
```

Run interactively:

```sh
docker run --rm -it ghcr.io/grahamcrackers/node24-pnpm:latest sh
```

## Adding extra packages

These images are Alpine-based, so use `apk` to add packages in your Dockerfile:

```dockerfile
FROM ghcr.io/grahamcrackers/node22-pnpm:latest

RUN apk add --no-cache nano jq curl git
```

The `--no-cache` flag skips the local index cache, keeping the image smaller. To find a package name:

```sh
docker run --rm ghcr.io/grahamcrackers/node22-pnpm:latest apk search <name>
```
