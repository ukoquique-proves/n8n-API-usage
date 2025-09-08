# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.0] - 2025-09-07

### Fixed
- Webhook response and validation logic now robust and always returns valid JSON.
- Patched workflow validation logic using the API for reliable field checking.
- Confirmed correct responses for both valid and invalid input.
- Environment is stable and ready for next CRM automation steps (ChatGPT/CRM integration).


## [1.1.0] - 2025-09-07

### Security
- Moved sensitive credentials (username, password, API key) from `README.md` to a secure `.env` file.
- Created a `.gitignore` file to prevent the `.env` file from being committed to version control.
- Configured `docker-compose.yml` to use environment variables from `.env` for basic authentication, protecting the n8n UI with a login screen.

### Added
- Verified that the n8n API is enabled and fully functional using a `curl` test.
- Confirmed successful authentication using the generated API key.

## [1.0.0] - 2025-09-07

### Added
- Initial project setup for stable n8n automation platform
- Docker Compose configuration for n8n version 1.108.2
- Comprehensive README.md with setup instructions and troubleshooting guidance
- Support for both Docker and manual installation methods
- Persistent data storage using Docker volumes
- Port mapping configuration (localhost:5678)

### Changed
- Updated n8n version from 1.108.0 to 1.108.2 in docker-compose.yml for improved API key compatibility

### Fixed
- Corrected Docker Compose configuration to use the recommended stable version
- Ensured proper version alignment between documentation and configuration files

### Deployment
- Successfully deployed n8n automation platform using Docker Compose
- Verified service accessibility at http://localhost:5678
- Confirmed container stability and auto-restart functionality
- Validated API key authentication support for automation scenarios

### Technical Details
- **Docker Version**: 28.1.1
- **Docker Compose Version**: v2.35.1
- **n8n Version**: 1.108.2 (stable release with reliable API support)
- **Container Name**: old_n8n-n8n-1
- **Data Volume**: n8n_data (persistent storage)
- **Network Port**: 5678 (HTTP)

### Notes
- This version is specifically chosen for maximum API compatibility
- Legacy API endpoints (`X-N8N-API-KEY`) are fully supported
- Container automatically restarts on failure
- All workflow data persists across container restarts
- Setup process completed successfully with full functionality verified
