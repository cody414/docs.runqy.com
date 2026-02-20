# runqy

<p align="center">
  <img src="assets/logo.svg" alt="runqy logo" width="120" />
</p>

<p align="center">
  <strong>Open-source task queue for AI workloads.</strong><br/>
  Deploy workers anywhere, from your laptop to the cloud.
</p>

<p align="center">
  <a href="getting-started/quickstart/">Quick Start</a> ·
  <a href="getting-started/architecture/">Architecture</a> ·
  <a href="https://github.com/Publikey/runqy">GitHub</a>
</p>

---

## Why Runqy?

<div class="grid cards" markdown>

- :material-earth: **Workers Run Anywhere**
  
    Your laptop, on-prem servers, AWS, Azure, Runpod—any machine with an internet connection.
    
    [:octicons-arrow-right-24: Worker docs](worker/deployment/)

- :material-rocket-launch: **Zero-Touch Deployment**
  
    Workers pull code from Git, install dependencies, and start processing. No manual setup.
    
    [:octicons-arrow-right-24: How it works](getting-started/architecture/)

- :material-file-document: **Simple YAML Config**
  
    Define a queue in a few lines. One YAML file, one queue. Change config on the server; workers pick it up.
    
    [:octicons-arrow-right-24: Configuration](server/configuration/)

- :material-lock: **Built-in Secrets**
  
    Pass secrets to workers via encrypted environment variables. No plaintext credentials.
    
    [:octicons-arrow-right-24: Vaults guide](guides/vaults/)

- :material-language-python: **Go Server + Python SDK**
  
    Robust Go infrastructure, familiar Python developer experience for your tasks.
    
    [:octicons-arrow-right-24: Python SDK](python-sdk/)

- :material-chart-line: **Web Monitoring UI**
  
    Real-time dashboard with queue stats, worker health, and Prometheus metrics.
    
    [:octicons-arrow-right-24: Monitoring](guides/monitoring/)

</div>

---

## How It Compares

| Feature | Runqy | Celery | Temporal | Modal | BullMQ |
|---------|:-----:|:------:|:--------:|:-----:|:------:|
| Self-hosted | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :white_check_mark: |
| Workers anywhere | :white_check_mark: | :x: | :x: | :x: | :x: |
| Auto-deploy from Git | :white_check_mark: | :x: | :x: | :white_check_mark: | :x: |
| Deployment YAML | :white_check_mark: | :x: | :x: | :white_check_mark: | :x: |
| Built-in secrets | :white_check_mark: | :x: | :x: | :white_check_mark: | :x: |
| Monitoring UI | :white_check_mark: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Language | Go + Python | Python | Any | Python | Node.js |

**Best for:** ML inference, dynamic scaling, teams wanting Go infrastructure + Python tasks.

---

## 60-Second Quick Start

Get Runqy running locally:

=== "Docker (Recommended)"

    ```bash
    # Start the full stack (Redis + PostgreSQL + Server + Worker)
    curl -O https://raw.githubusercontent.com/Publikey/runqy/main/docker-compose.quickstart.yml
    docker-compose -f docker-compose.quickstart.yml up -d
    ```

=== "Manual"

    ```bash
    # Terminal 1: Redis
    docker run -d --name redis -p 6379:6379 redis:7-alpine
    
    # Terminal 2: Server
    curl -fsSL https://raw.githubusercontent.com/publikey/runqy/main/install.sh | sh
    REDIS_HOST=localhost RUNQY_API_KEY=dev-api-key runqy serve --sqlite
    
    # Terminal 3: Worker
    curl -fsSL https://raw.githubusercontent.com/publikey/runqy-worker/main/install.sh | sh
    runqy-worker --server http://localhost:3000 --key dev-api-key --queue quickstart-oneshot
    ```

Now enqueue a task:

```python
from runqy_python import RunqyClient

client = RunqyClient('http://localhost:3000', api_key='dev-api-key')
task = client.enqueue('quickstart-oneshot', {'message': 'Hello World!'})
print(f'Task ID: {task.task_id}')
```

Check results at [http://localhost:3000/monitoring/](http://localhost:3000/monitoring/)

[:octicons-arrow-right-24: Full Quick Start Guide](getting-started/quickstart/)

---

## Define a Queue

A queue is a simple YAML file:

```yaml
queues:
  image-resize:
    priority: 5
    deployment:
      git_url: "https://github.com/acme/image-worker.git"
      branch: "main"
      startup_cmd: "python main.py"
      mode: "one_shot"
```

Deploy it with one command:

```bash
runqy config create -f queue.yaml
```

Workers automatically clone the repo, install dependencies, and start processing.

[:octicons-arrow-right-24: Queue Configuration Reference](server/configuration/#queue-worker-definitions-yaml)

---

## Write a Task

```python
from runqy_python import task, load

@load
def setup():
    """Runs once when worker starts — load models, connect to DBs"""
    import torch
    return {"model": torch.load('model.pt')}

@task
def process_image(payload: dict, ctx: dict) -> dict:
    """Runs on every task"""
    model = ctx["model"]
    result = model.predict(payload["image_url"])
    return {"prediction": result, "confidence": 0.95}
```

- `@load` — Initialize expensive resources once (ML models, DB connections)
- `@task` — Handle each task, receives payload + context from `@load`

[:octicons-arrow-right-24: Python SDK Reference](python-sdk/decorators/)

---

## Enqueue Tasks

Three ways to submit work:

=== "Python SDK"

    ```python
    from runqy_python import RunqyClient
    
    client = RunqyClient('http://localhost:3000', api_key='your-key')
    
    # Single task
    task = client.enqueue('image-resize', {'image': 'img001.jpg'})
    
    # Batch (35,000-50,000/s throughput)
    tasks = [{'image': f'img{i:03d}.jpg'} for i in range(1000)]
    result = client.enqueue_batch('image-resize', tasks)
    ```

=== "REST API"

    ```bash
    curl -X POST http://localhost:3000/queue/add \
      -H "Authorization: Bearer your-key" \
      -H "Content-Type: application/json" \
      -d '{"queue": "image-resize", "data": {"image": "img001.jpg"}}'
    ```

=== "CLI"

    ```bash
    runqy task enqueue -q image-resize -p '{"image": "img001.jpg"}'
    ```

[:octicons-arrow-right-24: Enqueueing Guide](guides/enqueueing-tasks/)

---

## Architecture

<figure markdown>
  ![Architecture](assets/architecture.png){ width="700" }
  <figcaption>Tasks flow from clients → server → Redis → workers anywhere</figcaption>
</figure>

**Key insight:** Workers are stateless. They only need the server URL.

1. Worker calls `POST /worker/register`
2. Server returns: Redis creds, Git repo, queue config, secrets
3. Worker clones code, builds virtualenv, starts Python process
4. Worker dequeues tasks from Redis, processes via stdin/stdout

[:octicons-arrow-right-24: Architecture Deep Dive](getting-started/architecture/)

---

## Examples

Real-world use cases to get you started:

| Example | Description |
|---------|-------------|
| [quickstart-oneshot](https://github.com/Publikey/runqy/tree/main/examples/quickstart-oneshot) | Simple task execution |
| [quickstart-longrunning](https://github.com/Publikey/runqy/tree/main/examples/quickstart-longrunning) | Long-running worker processes |
| [data-pipeline](https://github.com/Publikey/runqy/tree/main/examples/data-pipeline) | Multi-step data processing (API calls, ETL) |
| [webhook-processor](https://github.com/Publikey/runqy/tree/main/examples/webhook-processor) | Event-driven webhook handling (Stripe, GitHub) |
| [scheduled-tasks](https://github.com/Publikey/runqy/tree/main/examples/scheduled-tasks) | Cron-like healthchecks, reports, cleanup |
| [multi-queue](https://github.com/Publikey/runqy/tree/main/examples/multi-queue) | Priority-based routing (critical, standard, bulk) |
| [gpu-inference](https://github.com/Publikey/runqy/tree/main/examples/gpu-inference) | GPU-accelerated image generation with Stable Diffusion |

---

## Performance

| Method | Throughput | Use Case |
|--------|------------|----------|
| HTTP single enqueue | ~800-1,000/s | Simple integrations |
| HTTP batch enqueue | 35,000-50,000/s | High-volume ingestion |
| Direct Redis | 40,000-80,000/s | Maximum performance |

[:octicons-arrow-right-24: Performance tuning](guides/enqueueing-tasks/#quick-comparison)

---

## What's Next?

<div class="grid cards" markdown>

- :material-play-circle: **[Quick Start](getting-started/quickstart/)**
  
    Get running in 60 seconds

- :material-sitemap: **[Architecture](getting-started/architecture/)**
  
    Understand how components work together

- :material-cog: **[Server Config](server/configuration/)**
  
    Environment variables, YAML queues, vaults

- :material-language-python: **[Python SDK](python-sdk/)**
  
    `@load`, `@task`, and the client library

- :material-truck-delivery: **[Result Delivery](guides/result-delivery/)**
  
    Webhooks, S3, database patterns

- :material-shield-check: **[Production Checklist](guides/production-checklist/)**
  
    Security, monitoring, scaling

</div>

---

<p align="center">
  <strong>Your workers, your machines, your rules.</strong>
</p>

<p align="center">
  Built on <a href="https://github.com/hibiken/asynq">asynq</a> · 
  <a href="https://github.com/Publikey/runqy">GitHub</a> · 
  <a href="https://github.com/Publikey/runqy/blob/main/LICENSE">MIT License</a>
</p>
