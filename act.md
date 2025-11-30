
# `act` – Run GitHub Actions Locally

`act` is a command-line tool that lets you **run GitHub Actions workflows locally** using Docker. It simulates the GitHub Actions environment on your machine, enabling faster testing and debugging without pushing commits or triggering remote workflows.

---

## Key Features
- **Local Execution**: Run workflows without committing or pushing to GitHub.
- **Docker-Based**: Uses Docker containers to replicate GitHub Actions runners.
- **Event Simulation**: Supports common events like `push`, `pull_request`, and custom events.
- **Secrets & Environment**: Load secrets from `.secrets` file or environment variables.
- **Matrix Builds**: Handles job matrices similar to GitHub Actions.

---

## Installation
```bash
# macOS/Linux
brew install act
```

## Usage

### Run default workflow for push event
```bash
act
```

### Run workflow for a specific event
```bash
act pull_request
```

### Use a specific platform image
```
act -P ubuntu-latest=ghcr.io/catthehacker/ubuntu:act-latest
```


