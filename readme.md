# Agentic Chatbot CI/CD on AWS (Docker + GitHub Actions)

## 1. Why CI/CD Beats Manual EC2 Deploys

Manual server updates force you to stop the app, copy files, and restart services—leaving users with errors during changes (4:23). A **CI/CD pipeline** automates validation, container builds, and deployment on pushes to `main` (0:55).

| **Dimension** | **Manual EC2 Deployment** | **GitHub Actions + Docker CI/CD** |
| --- | --- | --- |
| **Trigger** | SSH in and copy/restart by hand | `git push origin main` (25:01) |
| **Environment Drift** | Host Python packages diverge | Same container image every run (15:38) |
| **Docs-Only Edits** | Easy to redeploy by mistake | `paths-ignore` skips `README.md` (25:12) |
| **Secrets Handling** | `.env` copied around servers | Stored in GitHub Actions secrets (28:35) |
| **CI Server Setup** | Self-managed Jenkins/CircleCI (7:13) | Built into GitHub (7:09) |

---

## 2. Deployment Architecture

The video isolates only the runtime files (`app.py`, `backend.py`, `requirements.txt`) into a clean repo (8:52), pushes images to **Docker Hub** (15:45), and deploys onto an **Ubuntu EC2** instance registered as a **self-hosted runner** (17:38).

```mermaid
flowchart TD
    Dev["Local Repo<br/>app.py + backend.py + requirements.txt"] -->|git push origin main| GH["GitHub Repository"]
    GH -->|Ignore README-only edits| CI["Job 1: Continuous Integration<br/>(ubuntu-latest)"]
    CI --> Build["Job 2: Build & Push Image<br/>(Docker Hub)"]
    Build --> Reg[("Docker Hub<br/>docker.io/<user>/<image>")]
    Reg --> CD["Job 3: Continuous Deployment<br/>(runs-on: self-hosted on EC2)"]
    CD --> Run["Pull Image & Restart Container<br/>Port 8501:8501 + Env Secrets"]
    Run --> User["Browser<br/>http://<ec2-public-dns>:8501"]
```

---

## 3. Repository Layout & Container Setup

Keep local persistence artifacts out of Git before pushing so you do not ship stale local state (51:02).

```text
.
├── .github/
│   └── workflows/
│       └── cicd.yml
├── .dockerignore
├── Dockerfile
├── app.py
├── backend.py
└── requirements.txt
```

### `Dockerfile`

Includes `build-essential` for compiled wheels and `libgomp1` for `faiss-cpu` (20:44), then exposes Streamlit's default port `8501` (21:20).

```dockerfile
FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libgomp1 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8501

CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

### `.dockerignore`

Prevents virtualenvs, secrets, and local state files from entering the build context (21:31):

```text
.git
.github
.venv
venv
__pycache__
*.pyc
.env
*.db
*.sqlite
```

---

## 4. GitHub Actions Workflow (`.github/workflows/cicd.yml`)

Must live under `.github/workflows/` (22:36). Runs three jobs: CI checks, Docker Hub build/push, and container restart on the `self-hosted` EC2 runner (26:04).

```yaml
name: Streamlit AWS CICD

on:
  push:
    branches: [main]
    paths-ignore:
      - "README.md"
  workflow_dispatch:

concurrency:
  group: streamlit-aws-cicd
  cancel-in-progress: true

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: python -m py_compile app.py backend.py

  build-and-push:
    needs: ci
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ${{ secrets.REGISTRY }}
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKER_USERNAME }}/${{ secrets.IMAGE_NAME }}:latest

  deploy:
    needs: build-and-push
    runs-on: self-hosted
    env:
      REGISTRY: ${{ secrets.REGISTRY }}
      DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}
      DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
      IMAGE_NAME: ${{ secrets.IMAGE_NAME }}
      GOOGLE_API_KEY: ${{ secrets.GOOGLE_API_KEY }}
      OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      TAVILY_API_KEY: ${{ secrets.TAVILY_API_KEY }}
      OPENWEATHER_API_KEY: ${{ secrets.OPENWEATHER_API_KEY }}
      LANGSMITH_TRACING: ${{ secrets.LANGSMITH_TRACING }}
      LANGSMITH_ENDPOINT: ${{ secrets.LANGSMITH_ENDPOINT }}
      LANGSMITH_API_KEY: ${{ secrets.LANGSMITH_API_KEY }}
      LANGSMITH_PROJECT: ${{ secrets.LANGSMITH_PROJECT }}
    steps:
      - name: Validate required secrets
        run: |
          test -n "$DOCKER_USERNAME"
          test -n "$IMAGE_NAME"
          test -n "$GOOGLE_API_KEY"
      - name: Pull and restart container
        run: |
          echo "$DOCKER_PASSWORD" | docker login "$REGISTRY" -u "$DOCKER_USERNAME" --password-stdin
          docker pull "$DOCKER_USERNAME/$IMAGE_NAME:latest"
          docker rm -f agentic-chatbot || true
          docker run -d --name agentic-chatbot --restart unless-stopped \
            -p 8501:8501 \
            -e GOOGLE_API_KEY \
            -e OPENAI_API_KEY \
            -e TAVILY_API_KEY \
            -e OPENWEATHER_API_KEY \
            -e LANGSMITH_TRACING \
            -e LANGSMITH_ENDPOINT \
            -e LANGSMITH_API_KEY \
            -e LANGSMITH_PROJECT \
            "$DOCKER_USERNAME/$IMAGE_NAME:latest"
```

---

## 5. AWS Setup, Runner & Secrets Checklist

1. **IAM user:** Create a dedicated user (no spaces in the username) (29:52), attach `AmazonEC2FullAccess` for the walkthrough (30:12), and generate CLI access keys (31:54).
2. **EC2 instance:** Launch **Ubuntu** on `t2.medium` (2 vCPU, 4 GB RAM) with **32 GB** storage, create a key pair, and allow HTTP/HTTPS (33:20).
3. **Host setup:** Update packages and install Docker on EC2, then verify with `docker --version` (36:45).
4. **Self-hosted runner:** In GitHub `Settings -> Actions -> Runners -> New self-hosted runner -> Linux`, run the download/config/start commands on EC2 and keep the `self-hosted` label so `runs-on: self-hosted` matches (39:16).
5. **Security group inbound rule:** Open custom TCP port **`8501`** (restrict source CIDR in real deployments instead of `0.0.0.0/0`), then visit `http://<public-dns>:8501` (55:16).
6. **Teardown after testing:** Terminate (not just stop) the EC2 instance (1:04:18), deactivate/delete the IAM user and keys (1:04:35), and prune old Docker Hub images if needed (1:05:00).

| **Secret Group** | **GitHub Repository Secrets** |
| --- | --- |
| **Registry & Image** | `REGISTRY` (`docker.io`), `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `IMAGE_NAME` (18:40) |
| **AWS** | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` (e.g., `us-east-1`) (18:40) |
| **Models & Tools** | `GOOGLE_API_KEY`, `OPENAI_API_KEY` (if used), `TAVILY_API_KEY`, `OPENWEATHER_API_KEY` (19:20) |
| **LangSmith** | `LANGSMITH_TRACING` (`true`, unquoted), `LANGSMITH_ENDPOINT`, `LANGSMITH_API_KEY`, `LANGSMITH_PROJECT` (19:25) |

---

## 6. Production Caveats

* **Brief restart gap:** `docker rm -f` followed by `docker run` still drops active WebSocket sessions for a few seconds. Streamlit also keeps session state in memory unless externalized.
* **HITL & RAG state:** Local checkpoints or FAISS indexes inside a container vanish on `docker rm -f` (51:11). Move checkpointers and vector stores to managed/external storage before calling it durable.
* **Over-broad IAM & `0.0.0.0/0`:** `AmazonEC2FullAccess` (30:12) and world-open `8501` (55:54) are demo shortcuts. Put TLS + auth on a reverse proxy (Caddy/Nginx/ALB) and scope IAM to what the workflow actually calls.
* **Docker Hub vs. ECR:** Docker Hub keeps setup simple (27:19), while private apps on AWS usually fit **Amazon ECR** (27:19) with IAM roles instead of long-lived passwords.
* **Runner lifecycle:** Running `./run.sh` in an interactive shell stops when the runner process dies; install the runner as a `systemd` service (`./svc.sh install && ./svc.sh start`).

---

## 7. Interview Questions & Answers

1. **Why is `docker rm -f && docker run` not true zero-downtime deployment?**
   * **Answer:** Stopping the old container before starting the new one creates a startup window where port `8501` refuses connections and drops active Streamlit sessions.
2. **Why install `libgomp1` in `python:3.11-slim` for a RAG chatbot?**
   * **Answer:** Slim images omit OpenMP runtime libraries that native extensions like `faiss-cpu` need at import or search time (20:53).
3. **Why use a self-hosted runner on EC2 here instead of SSHing from `ubuntu-latest`?**
   * **Answer:** The runner polls GitHub outbound, so you do not have to expose SSH (`22`) to GitHub's changing IP ranges or manage SSH private keys in secrets.
4. **What breaks when you redeploy a LangGraph HITL chatbot backed by local files or RAM?**
   * **Answer:** Paused `thread_id` checkpoints disappear when the container is replaced, so `Command(resume=...)` cannot recover interrupted tool approvals.
5. **Why keep `paths-ignore: ["README.md"]` with `workflow_dispatch`?**
   * **Answer:** Doc edits skip unnecessary image builds (25:12), while `workflow_dispatch` lets you trigger a deploy manually without a dummy commit.
Use code with caution.
If you want to adapt README-v21.md for your own repo, let me know:
• Your state backend (Postgres checkpointer, external vector DB, etc.)
• Your ingress setup (Nginx/Caddy TLS, ALB, or EC2-only)
I can update cicd.yml and add a matching reverse-proxy config.
