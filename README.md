# OLD_N8N Project

This project sets up a stable and automatable instance of [n8n](https://n8n.io/) using Docker Compose, specifically pinned to version `1.108.2`. This version is recommended for automation scenarios where API key authentication via `X-N8N-API-KEY` is required and known to work reliably.

## Features
- **Stable n8n Version**: Uses `n8n:1.108.2` for maximum API compatibility
- **Easy Setup**: All configuration handled via Docker Compose
- **Persistent Data**: Workflow data is stored in a Docker volume

## Getting Started

### Prerequisites
- [Docker](https://docs.docker.com/engine/install/) and Docker Compose must be installed on your system.

### Setup Instructions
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

## Why Version 1.108.2?
Due to recent changes in n8n's API authentication, automation using API keys may not work as expected in newer versions. Version `1.108.2` is recommended for stable API key support.

## Troubleshooting

### [2025-09-07] Webhook and Validation Fix
- n8n webhook now always returns valid JSON after API-driven patching.
- Validation logic robust for both valid and invalid input.
- Environment is stable and ready for ChatGPT/CRM integration.


### Docker Image Pull Issues
If you encounter Docker image pull failures (common with slow/unstable connections):

1. **Try a different mirror** (already configured in `/etc/docker/daemon.json`):
   ```bash
   sudo systemctl restart docker  # if using systemd
   # or
   sudo pkill dockerd && sudo dockerd &
   ```

2. **Manual image download** (recommended for persistent issues):
   ```bash
   # On a machine with better connectivity:
   docker pull n8nio/n8n:1.108.2
   docker save n8nio/n8n:1.108.2 -o n8n-1.108.2.tar
   
   # Transfer n8n-1.108.2.tar to this machine, then:
   docker load < n8n-1.108.2.tar
   ```

3. **Alternative versions** (if 1.108.2 is unavailable):
   - Try `n8nio/n8n:1.108.0` or `n8nio/n8n:1.107.0`
   - Update the version in `docker-compose.yml` accordingly

### General Issues
- If you encounter issues with Docker or package installation, ensure your system is up-to-date and all dependencies are resolved.
- For help, see the [n8n documentation](https://docs.n8n.io/) or open an issue.

## License
This project is for personal or internal use. See n8n's [license](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) for details.

## AI Assistant Plan

The plan and tasks for the AI assistant working on this project can be found at:
`/home/uko/.codeium/windsurf/brain/05ccd5ba-2dda-4aaa-8670-ec47d1e8ba53/plan.md`


