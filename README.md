# Norman's Open Webui

A containerized, bare-metal deployment of **OpenWebUI** paired with **Apache Tika** for document extraction and **Open Terminal** for sandboxed code and shell execution.

## Architecture & Services

| Service | Image | Port (Host) | Purpose |
| :--- | :--- | :--- | :--- |
| **`open-webui`** | `ghcr.io/open-webui/open-webui:v0.13.5` | `9999` (`host` network) | Main web interface, model routing (Ollama + OpenAI), and S3 knowledge storage |
| **`tika`** | `apache/tika:3.2.3.0-full` | `9998` | Document parsing and text extraction engine (PDF, DOCX, XLSX, etc.) |
| **`open-terminal-1`** | `ghcr.io/open-webui/open-terminal:0.18.8` | `8881` | Multi-user sandboxed terminal environment for AI tool execution |

> **Networking Note:** `open-webui` runs in `host` network mode so it can communicate directly over `127.0.0.1` with a host-level Ollama instance (`11434`), Tika (`9998`), and Open Terminal (`8881`).

---

## Repository Structure

```text
normans-open-webui/
├── docker-compose.yml   # Service definitions for OpenWebUI, Tika, and Open Terminal
├── .env.example         # Template for required environment variables and secrets
├── .gitignore           # Excludes local .env secrets and runtime data files
└── README.md            # Setup, configuration, and maintenance guide
```

---

## Prerequisites

- **Docker** & **Docker Compose** (v2+)
- **Ollama** running on the host at `http://127.0.0.1:11434` (if using local models)
- **AWS S3** bucket (or S3-compatible storage) configured for knowledge/file storage
- Host directory `/data/open-terminal-1` with appropriate read/write permissions

---

## Setup & Deployment

### 1. Clone the Repository
```bash
git clone [https://github.com/frenoid/normans-open-webui.git](https://github.com/frenoid/normans-open-webui.git)
cd normans-open-webui
```

### 2. Configure Environment Variables
Copy the example environment file and populate it with your credentials:
```bash
cp .env.example .env
vim .env
```

Key variables to configure in `.env`:
- `WEBUI_NAME`: Display name for the UI (e.g., `"Norman's Open Webui"`)
- `WEBUI_SECRET_KEY`: Random hex string for session signing (`openssl rand -hex 32`)
- `OPENAI_API_KEY`: Your OpenAI API key
- `S3_*`: AWS S3 bucket credentials, region, and endpoint for RAG/file persistence
- `OPEN_TERMINAL_API_KEY`: Bearer token used to authenticate OpenWebUI with Open Terminal

### 3. Prepare Volumes & Host Paths
If deploying on a fresh node where the external `open-webui` volume does not yet exist, create it first:
```bash
docker volume create open-webui
sudo mkdir -p /data/open-terminal-1
```

### 4. Start the Stack
```bash
docker compose up -d
```

Once running, access the interface at `http://<server-ip>:9999`.

---

## Connecting Services in OpenWebUI

After logging in as an administrator, verify these endpoints in **Admin Panel → Settings**:

1. **Documents (Apache Tika):**
   - **Content Extraction Engine:** `Tika`
   - **Tika Server URL:** `http://127.0.0.1:9998`
2. **Tools / Code Execution (Open Terminal):**
   - **URL:** `http://127.0.0.1:8881`
   - **API Key:** Matches `OPEN_TERMINAL_API_KEY` in `.env`

---

## Maintenance

- **View logs:**
  ```bash
  docker compose logs -f
  ```
- **Update images:**
  Update the image tags in `docker-compose.yml`, then recreate containers:
  ```bash
  docker compose up -d --pull always
  ```
- **Stop services:**
  ```bash
  docker compose down
  ```

