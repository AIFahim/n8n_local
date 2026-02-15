# n8n Local Setup with Ollama

A Docker Compose setup to run [n8n](https://n8n.io/) (workflow automation) alongside [Ollama](https://ollama.ai/) (local LLM inference) for building AI-powered automation workflows locally.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) installed
- Ollama Docker volume created (see setup below)

## Setup

### 1. Create the Ollama volume

The Ollama volume is defined as `external`, so you need to create it before starting the services:

```bash
docker volume create ollama
```

### 2. Start the services

```bash
docker compose up -d
```

### 3. Pull an LLM model in Ollama

```bash
docker exec -it ollama ollama pull llama3
```

You can replace `llama3` with any [supported model](https://ollama.ai/library).

## Access

| Service | URL                        |
|---------|----------------------------|
| n8n     | http://localhost:5678      |
| Ollama  | http://localhost:11434     |

### n8n Default Credentials

- **Username:** `admin`
- **Password:** `admin`

> Change these credentials in `docker-compose.yml` before using in any non-local environment.

## Connecting n8n to Ollama

When configuring an Ollama node in n8n, use the following base URL:

```
http://ollama:11434
```

This uses Docker's internal networking so n8n can communicate with Ollama directly.

## Managing Services

```bash
# Stop services
docker compose down

# View logs
docker compose logs -f

# Restart services
docker compose restart
```

## Configuration

| Environment Variable       | Service | Description              |
|----------------------------|---------|--------------------------|
| `N8N_BASIC_AUTH_USER`      | n8n     | Basic auth username      |
| `N8N_BASIC_AUTH_PASSWORD`  | n8n     | Basic auth password      |
| `GENERIC_TIMEZONE`         | n8n     | Timezone (default: Asia/Dhaka) |
| `OLLAMA_ORIGINS`           | Ollama  | Allowed CORS origins     |
| `OLLAMA_HOST`              | Ollama  | Host binding address     |

## Data Persistence

- **n8n workflows and data** are stored in the `n8n_data` Docker volume.
- **Ollama models** are stored in the `ollama` Docker volume.

Data persists across container restarts. To fully reset, remove the volumes:

```bash
docker compose down -v
```
