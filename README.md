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
docker exec ollama ollama pull llama3.2
```

You can replace `llama3.2` with any [supported model](https://ollama.ai/library).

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

When configuring an Ollama credential in n8n:

1. Go to **Credentials** > **New Credential** > **Ollama API**
2. Set **Base URL** to:
   ```
   http://ollama:11434
   ```
3. Leave the **API Key** field **empty** (not required for default Ollama)
4. Save and test the connection

> **Important:** Do NOT use `http://localhost:11434` — this won't work because n8n runs inside a Docker container. Use the service name `ollama` instead, which resolves via Docker's internal network.

## Docker Commands Reference

### Container Management

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Start/Stop/Restart individual containers
docker start n8n
docker stop n8n
docker restart ollama

# View container logs
docker logs n8n
docker logs ollama --tail 50

# Enter a container shell
docker exec -it ollama bash
```

### Docker Compose

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# Restart all services
docker compose restart

# View status
docker compose ps

# View logs (follow mode)
docker compose logs -f
```

### Ollama Model Management

```bash
# List installed models
docker exec ollama ollama list

# Pull a new model
docker exec ollama ollama pull <model-name>

# Remove a model
docker exec ollama ollama rm <model-name>

# Check Ollama version
docker exec ollama ollama --version
```

### Available Models

Some popular models you can pull:

| Model | Command | Size | Use Case |
|-------|---------|------|----------|
| Llama 3.2 (3B) | `ollama pull llama3.2` | ~2.0 GB | General purpose |
| Llama 3.2 (1B) | `ollama pull llama3.2:1b` | ~1.3 GB | Lightweight/fast |
| Qwen 2.5 (3B) | `ollama pull qwen2.5:3b` | ~1.9 GB | General purpose |
| Qwen 2.5 (1.5B) | `ollama pull qwen2.5:1.5b` | ~986 MB | Lightweight |
| Mistral (7B) | `ollama pull mistral` | ~4.1 GB | General purpose |
| CodeLlama | `ollama pull codellama` | ~3.8 GB | Code generation |
| Nomic Embed Text | `ollama pull nomic-embed-text` | ~274 MB | Embeddings |
| LLaVA (7B) | `ollama pull llava:7b` | ~4.7 GB | Vision/multimodal |

### Volumes & Cleanup

```bash
# List volumes
docker volume ls

# Check disk usage
docker system df
```

## Configuration

| Environment Variable       | Service | Description              |
|----------------------------|---------|--------------------------|
| `N8N_BASIC_AUTH_USER`      | n8n     | Basic auth username      |
| `N8N_BASIC_AUTH_PASSWORD`  | n8n     | Basic auth password      |
| `GENERIC_TIMEZONE`         | n8n     | Timezone (default: Asia/Dhaka) |
| `OLLAMA_ORIGINS`           | Ollama  | Allowed CORS origins (`*` allows all) |
| `OLLAMA_HOST`              | Ollama  | Host binding address     |

## Data Persistence

- **n8n workflows and data** are stored in the `n8n_data` Docker volume.
- **Ollama models** are stored in the `ollama` Docker volume (external).

Data persists across container restarts. To fully reset, remove the volumes:

```bash
docker compose down -v
```

## Troubleshooting

### "Couldn't connect" when adding Ollama credential in n8n
- Make sure the Base URL is `http://ollama:11434` (not `localhost`)
- Verify Ollama is running: `docker ps --filter name=ollama`
- Check Ollama has `OLLAMA_ORIGINS=*` set in `docker-compose.yml`
- Restart n8n after Ollama starts: `docker restart n8n`

### "Model not found" error in n8n AI Agent
- Pull the model first: `docker exec ollama ollama pull <model-name>`
- Verify it's installed: `docker exec ollama ollama list`

### Models missing after recreating Ollama container
- The `ollama` volume is set as `external` to preserve models across container recreations
- If models are missing, ensure the volume exists: `docker volume ls | grep ollama`
- Create it if needed: `docker volume create ollama`
