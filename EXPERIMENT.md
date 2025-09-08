# OLD_N8N Project

This project sets up a stable and automatable instance of [n8n](https://n8n.io/) using Docker Compose, specifically pinned to version `1.108.2`. This version is recommended for automation scenarios where API key authentication via `X-N8N-API-KEY` is required and known to work reliably.

## Features
- **Stable n8n Version**: Uses `n8n:1.108.2` for maximum API compatibility
- **Easy Setup**: All configuration handled via Docker Compose
- **Persistent Data**: Workflow data is stored in a Docker volume

## Getting Started

### Prerequisites
- [Docker](https://docs.docker.com/engine/install/) and Docker Compose must be installed on your system (recommended).
- If running n8n outside Docker, you must use the exact Node.js version required by your chosen n8n release. See below for details.

### Setup Instructions (Docker, Recommended)
1. Clone or copy this repository.
2. Ensure Docker is running.
3. Start n8n with:
   ```bash
   docker compose up -d
   ```
   or (if using older Docker):
   ```bash
   docker-compose up -d
   ```
4. Access n8n at: [http://localhost:5678](http://localhost:5678)

### Running n8n Without Docker (Advanced)
If you want to run n8n directly (not in Docker), you **must match the Node.js version to the n8n version**:
- n8n <1.0: usually Node.js 16 or 18
- n8n 1.40+: often Node.js 18 or 20
- n8n 1.98+: Node.js 20 required

**Tip:** Use [nvm](https://github.com/nvm-sh/nvm) to manage Node.js versions:
```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
source ~/.bashrc
nvm install 18   # or the version you need
nvm use 18
```
Then retry installing your chosen n8n version.

### Pinning to Stable Older Releases
For legacy API support (e.g., `X-N8N-API-KEY`), you may need an older n8n version (e.g., 0.232–0.236). Example:
```bash
git clone https://github.com/n8n-io/n8n.git
cd n8n
git checkout 0.236.3   # or whichever version you want
npm install   # or pnpm install, depending on the repo version
npm run build
npm run start
```
See `TROUBLESHOOTING.md` for more notes on building from source.

### Using Docker for Legacy Versions
If npm/pnpm fails, Docker isolates everything:
```bash
docker run -it --rm \
  -p 5678:5678 \
  -e N8N_API_ENABLED=true \
  -e N8N_ENDPOINT=api \
  n8nio/n8n:0.236.3
```
This avoids Node/npm issues by using a prebuilt container.

### Advanced: API Restoration & Customization
- To restore or expose legacy API endpoints, see `packages/cli/src/api/` in the n8n codebase.
- You can patch the code or use a legacy Docker image (e.g., 0.232.x) that still has APIs working out of the box.
- See `TROUBLESHOOTING.md` for more advanced troubleshooting and build notes.

## Why Version 1.108.2?
Due to recent changes in n8n's API authentication, automation using API keys may not work as expected in newer versions. Version `1.108.2` is recommended for stable API key support.

## Troubleshooting

For troubleshooting tips and solutions to common issues, please refer to the [TROUBLESHOOTING.md](TROUBLESHOOTING.md) file.

## License
This project is for personal or internal use. See n8n's [license](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) for details.
