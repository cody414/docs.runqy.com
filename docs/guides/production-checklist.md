# Production Checklist

Before deploying Runqy to production, work through this checklist to ensure security, reliability, and observability.

---

## Security

### :material-key: API Authentication

- [ ] **Set a strong API key** (min 32 characters, random)
  
    ```bash
    # Generate a secure key
    openssl rand -hex 32
    
    # Set it
    export RUNQY_API_KEY="your-generated-key"
    ```

- [ ] **Rotate keys periodically** — Update `RUNQY_API_KEY` and restart server

- [ ] **Use HTTPS in production** — Put Runqy behind a reverse proxy (nginx, Caddy, Traefik)

### :material-lock: Secrets Management

- [ ] **Set vault master key** for encrypted secrets
  
    ```bash
    # Generate 256-bit key
    openssl rand -base64 32
    
    export RUNQY_VAULT_MASTER_KEY="your-base64-key"
    ```

- [ ] **Store secrets in vaults, not YAML** — Never commit credentials to Git

- [ ] **Use vault references in queue config**
  
    ```yaml
    deployment:
      vaults:
        - api-keys
        - model-credentials
    ```

### :material-shield: Network Security

- [ ] **Enable Redis TLS**
  
    ```bash
    runqy serve --redis-tls --redis-uri rediss://user:pass@host:6380
    ```

- [ ] **Enable PostgreSQL SSL**
  
    ```bash
    export DATABASE_SSL=require
    ```

- [ ] **Restrict monitoring UI access** — Use firewall rules or auth proxy

- [ ] **Set read-only monitoring** (optional)
  
    ```bash
    export ASYNQ_READ_ONLY=true
    ```

### :material-account-lock: Session Security

- [ ] **Set JWT secret** so dashboard sessions survive restarts
  
    ```bash
    openssl rand -hex 32
    export RUNQY_JWT_SECRET="your-jwt-secret"
    ```

---

## Database

### :material-database: PostgreSQL (Required for Production)

- [ ] **Use PostgreSQL, not SQLite** — SQLite is for development only
  
    ```bash
    export DATABASE_HOST=your-pg-host
    export DATABASE_PORT=5432
    export DATABASE_USER=runqy
    export DATABASE_PASSWORD=secure-password
    export DATABASE_DBNAME=runqy_prod
    export DATABASE_SSL=require
    ```

- [ ] **Enable connection pooling** — Use PgBouncer for high-traffic deployments

- [ ] **Set up automated backups** — pg_dump or managed backup service

- [ ] **Monitor connection count** — Alert if approaching `max_connections`

### :material-memory: Redis

- [ ] **Use Redis 7.x** — Redis 8.x is NOT supported (Lua script incompatibility)

- [ ] **Enable persistence** (AOF or RDB) for task durability

- [ ] **Set memory limits** — Especially if `redis_storage: true`
  
    ```
    maxmemory 2gb
    maxmemory-policy allkeys-lru
    ```

- [ ] **Use Redis Sentinel or Cluster** for high availability

- [ ] **Monitor memory usage** — Alert at 80% capacity

---

## Monitoring

### :material-chart-line: Prometheus Metrics

- [ ] **Expose metrics endpoint** — Available at `/metrics` by default

- [ ] **Configure Prometheus scraping**
  
    ```yaml
    # prometheus.yml
    scrape_configs:
      - job_name: 'runqy'
        static_configs:
          - targets: ['runqy-server:3000']
    ```

- [ ] **Enable time-series charts in dashboard**
  
    ```bash
    export PROMETHEUS_ADDRESS=http://prometheus:9090
    ```

### :material-bell-alert: Alerting

Set up alerts for:

- [ ] **Worker health** — `runqy_worker_healthy == 0`
- [ ] **Queue depth growing** — `runqy_queue_pending > threshold`
- [ ] **Task failure rate** — `rate(runqy_tasks_failed[5m]) > 0.1`
- [ ] **Worker heartbeat missing** — No heartbeat for > 60s
- [ ] **Redis memory** — Usage > 80%
- [ ] **PostgreSQL connections** — Approaching limit

### :material-monitor-dashboard: Dashboard

- [ ] **Access monitoring UI** at `/monitoring/`
- [ ] **Import Grafana dashboards** — See [Monitoring Guide](monitoring.md)
- [ ] **Set up on-call rotation** for alerts

---

## Scaling

### :material-server-network: Horizontal Scaling

- [ ] **Run multiple workers per queue** — Each worker = 1 Python process
  
    ```bash
    # Scale by running more worker instances
    runqy-worker --queue inference &
    runqy-worker --queue inference &
    runqy-worker --queue inference &
    ```

- [ ] **Use container orchestration** — Kubernetes, Docker Swarm, Nomad
  
    ```yaml
    # kubernetes deployment
    spec:
      replicas: 10
      containers:
        - name: worker
          image: ghcr.io/publikey/runqy-worker:latest
          env:
            - name: RUNQY_QUEUES
              value: "inference"
    ```

- [ ] **Auto-scale based on queue depth** — Use KEDA or custom HPA

### :material-priority-high: Priority Queues

- [ ] **Use sub-queues for priority routing**
  
    ```yaml
    queues:
      inference:
        sub_queues:
          - name: premium   # Paid users
            priority: 10
          - name: standard  # Free users
            priority: 3
    ```

- [ ] **Route by user tier in your API**
  
    ```python
    if user.is_premium:
        client.enqueue("inference.premium", payload)
    else:
        client.enqueue("inference.standard", payload)
    ```

### :material-speedometer: Throughput Optimization

- [ ] **Use batch API for bulk ingestion** — 35,000-50,000 tasks/s
  
    ```python
    client.enqueue_batch("myqueue", jobs)  # Not individual enqueue()
    ```

- [ ] **Direct Redis for maximum performance** — 40,000-80,000 tasks/s

- [ ] **Tune worker concurrency** — Match to CPU/GPU availability

---

## Reliability

### :material-refresh: Task Retries

- [ ] **Set appropriate `max_retry`** per queue
  
    ```yaml
    queues:
      inference:
        max_retry: 3  # Retry failed tasks up to 3 times
    ```

- [ ] **Handle retryable vs fatal errors** in task code
  
    ```python
    @task
    def process(payload, ctx):
        try:
            return do_work(payload)
        except TransientError:
            raise  # Will retry
        except FatalError as e:
            return {"error": str(e)}  # Won't retry
    ```

### :material-truck-delivery: Result Delivery

- [ ] **Implement webhook retries** with exponential backoff
  
    ```python
    for attempt in range(5):
        try:
            requests.post(webhook_url, json=result, timeout=30)
            break
        except requests.RequestException:
            time.sleep(2 ** attempt)
    ```

- [ ] **Use dead-letter queues** for failed deliveries

- [ ] **Log delivery failures** for investigation

### :material-power: Graceful Shutdown

- [ ] **Configure shutdown timeout**
  
    ```yaml
    worker:
      shutdown_timeout: 60s  # Wait for in-flight tasks
    ```

- [ ] **Handle SIGTERM in long tasks** — Checkpoint progress if needed

### :material-backup-restore: Disaster Recovery

- [ ] **Document recovery procedure** for:
    - Server failure → Restart from PostgreSQL state
    - Redis failure → Tasks may be lost if no persistence
    - Worker crash → Manual restart required (no auto-recovery)

- [ ] **Test failover scenarios** before going live

---

## Deployment

### :material-docker: Containerization

- [ ] **Use official images**
  
    ```bash
    docker pull ghcr.io/publikey/runqy:latest
    docker pull ghcr.io/publikey/runqy-worker:latest
    ```

- [ ] **Pin versions in production** — Don't use `:latest`
  
    ```yaml
    image: ghcr.io/publikey/runqy:v1.2.3
    ```

- [ ] **Set resource limits**
  
    ```yaml
    resources:
      limits:
        memory: "2Gi"
        cpu: "2"
    ```

### :material-cog: Configuration Management

- [ ] **Use environment variables** — Not hardcoded in images

- [ ] **Store config in Git** — Queue definitions as code

- [ ] **Enable config auto-reload** (optional)
  
    ```bash
    runqy serve --watch --config-repo https://github.com/org/configs
    ```

### :material-rocket-launch: Deployment Strategy

- [ ] **Use rolling deployments** for workers — Avoid downtime

- [ ] **Blue-green for server** — Test before switching traffic

- [ ] **Canary releases** for task code changes — Route % of traffic first

---

## Logging

### :material-text-box: Log Configuration

- [ ] **Enable structured logging** — JSON format for aggregation

- [ ] **Set appropriate log levels**
    - Production: `INFO`
    - Debugging: `DEBUG` (temporary)

- [ ] **Centralize logs** — Ship to ELK, Loki, CloudWatch, Datadog

### :material-text-search: Key Logs to Monitor

- [ ] **Task start/complete/fail** — With task IDs for tracing
- [ ] **Worker registration** — Track bootstrap success
- [ ] **Webhook delivery** — Success/failure with response codes
- [ ] **Error stack traces** — For debugging failures

---

## Pre-Launch Checklist

### One Week Before

- [ ] Load test with production-like traffic
- [ ] Verify monitoring and alerting works
- [ ] Test disaster recovery procedures
- [ ] Review security configuration
- [ ] Document runbooks for common issues

### Day Before

- [ ] Confirm all environment variables set
- [ ] Verify database backups are running
- [ ] Check Redis persistence is enabled
- [ ] Ensure on-call rotation is scheduled

### Launch Day

- [ ] Deploy with monitoring dashboard open
- [ ] Watch error rates for first hour
- [ ] Verify task processing latency is acceptable
- [ ] Confirm result delivery is working

---

## Quick Reference

### Environment Variables (Production)

```bash
# Server
export RUNQY_API_KEY="$(openssl rand -hex 32)"
export RUNQY_JWT_SECRET="$(openssl rand -hex 32)"
export RUNQY_VAULT_MASTER_KEY="$(openssl rand -base64 32)"

# PostgreSQL
export DATABASE_HOST=pg.example.com
export DATABASE_PORT=5432
export DATABASE_USER=runqy
export DATABASE_PASSWORD=secure-password
export DATABASE_DBNAME=runqy_prod
export DATABASE_SSL=require

# Redis
export REDIS_HOST=redis.example.com
export REDIS_PORT=6379
export REDIS_PASSWORD=redis-password
# Or use URI: export REDIS_URI=rediss://:pass@host:6380

# Monitoring
export PROMETHEUS_ADDRESS=http://prometheus:9090
```

### Health Check Endpoints

| Endpoint | Purpose |
|----------|---------|
| `GET /health` | Server liveness |
| `GET /ready` | Server readiness |
| `GET /metrics` | Prometheus metrics |
| `GET /monitoring/` | Web dashboard |

---

<p align="center">
  :material-checkbox-marked-circle: Ready for production? <a href="../getting-started/quickstart/">Deploy your first queue →</a>
</p>
