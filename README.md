# Kafka 4.3.0 Docker Compose Setup

A production-ready **3-node Kafka cluster** using **KRaft mode** (no ZooKeeper) optimized for local development and testing.

> **Development Only**: This setup uses PLAINTEXT (no encryption) and simplified auth. **Never deploy to production** without SASL/SSL, resource limits, and proper monitoring.

---

## Version Management

| Component | Version | Notes |
|-----------|---------|-------|
| Docker Image | `apache/kafka:4.3.0` | Pinned explicitly |
| CLI Tools | `4.2.0` or `4.3.0` | Match or use Docker exec |

> **Important**: The `latest` tag on Docker Hub may not point to `4.3.0`. Always pin versions explicitly in `docker-compose.yml`.

---

## Environment Configuration

### Setup .env File

1. Copy the example configuration:
```bash
cp .env.example .env
```

2. Modify `.env` as needed for your environment

### Key Configuration Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `KAFKA_VERSION` | `4.3.0` | Broker image version |
| `KAFKA_CLUSTER_ID` | `LXDGBDC5R36VPbXmM89oUg` | Unique cluster identifier (generate with `kafka-storage.sh random-uuid`) |
| `KAFKA_1_PORT`, `KAFKA_2_PORT`, `KAFKA_3_PORT` | `29092`, `39092`, `49092` | External client ports (change if already in use) |
| `KAFKA_1_JMX_PORT`, `KAFKA_2_JMX_PORT`, `KAFKA_3_JMX_PORT` | `9991`, `9992`, `9993` | JMX monitoring ports |
| `KAFKA_UI_PORT` | `8080` | Kafka UI dashboard port |
| `KAFKA_REPLICATION_FACTOR` | `3` | Topic replication factor |
| `KAFKA_MIN_ISR` | `2` | Minimum in-sync replicas |
| `KAFKA_AUTO_CREATE_TOPICS_ENABLE` | `false` | Auto-create topics (not recommended) |
| `KAFKA_GROUP_REBALANCE_DELAY_MS` | `0` | Consumer group rebalance delay |
| `COMPOSE_PROJECT_NAME` | `kafka-dev` | Docker Compose project name |

---

### Start the Kafka Cluster
```bash
docker compose up -d
```

### Verify All Brokers Are Healthy
```bash
docker compose ps
# All three kafka nodes should show "healthy" status
```

### Optional: Start Kafka UI Dashboard
```bash
docker compose --profile ui up -d
```

### Stop the Cluster
```bash
docker compose down
```

### Stop and Remove All Data
```bash
docker compose down -v  # -v removes volumes
```

## Cluster Architecture

| Node | Internal Port | External Port | JMX Port | Role |
|------|---------------|---------------|----------|------|
| kafka-1 | 19092 | 29092 | 9991 | Broker + Controller |
| kafka-2 | 19092 | 39092 | 9992 | Broker + Controller |
| kafka-3 | 19092 | 49092 | 9993 | Broker + Controller |

### Network & Cluster Details

- **Cluster ID**: `LXDGBDC5R36VPbXmM89oUg` (must match docker-compose.yml)
- **Internal Network**: `kafka-net` (Docker bridge network for inter-broker communication)
- **External Access**: localhost:29092, localhost:39092, localhost:49092
- **Replication Factor**: 3 (for internal topics)
- **Min ISR**: 2 (ensures fault tolerance)
- **Auto-Create Topics**: false (explicit topic management required)

## Connection Guide

### Where Your App Runs
| Scenario | Bootstrap Servers |
|----------|-------------------|
| Host machine (localhost) | localhost:29092,localhost:39092,localhost:49092 |
| Same Docker Compose project | kafka-1:19092,kafka-2:19092,kafka-3:19092 |
| Different Docker network | Add your service to kafka-net or use host IPs |

**Note**: Always include all 3 brokers for high availability. Never rely on a single endpoint.

## Installing Kafka CLI Scripts

### Option 1: Download from Apache Mirror (Recommended)

```bash
# Download using curl
curl -O https://archive.apache.org/dist/kafka/4.2.0/kafka_2.13-4.2.0.tgz

# Extract the archive
tar -xzf kafka_2.13-4.2.0.tgz

# Move to system path
sudo mv kafka_2.13-4.2.0 /usr/local/kafka

# Add to PATH in ~/.zshrc or ~/.bashrc
export PATH="/usr/local/kafka/bin:$PATH"

# Reload shell
source ~/.zshrc
```

> Note: Apache archive mirrors may lag behind Docker Hub. If 4.3.0 isn't available yet, use 4.2.0 for CLI tools — broker/client compatibility is maintained within minor versions.

### Option 2: Homebrew (macOS)
```bash
brew install kafka
kafka-topics --bootstrap-server localhost:29092 --list
```

### Option 3: Use Docker Container (No Installation Needed)
```bash
# List topics via Docker
docker exec -it kafka-1 kafka-topics.sh --bootstrap-server localhost:9092 --list

# Produce messages via Docker
docker exec -it kafka-1 kafka-console-producer.sh --bootstrap-server localhost:9092 --topic my-topic
```

## CLI Command Reference

**Suffix Note**: Apache Tarball & Docker use `.sh` (kafka-topics.sh), Homebrew omits `.sh` (kafka-topics)

### List Topics
```bash
kafka-topics.sh --bootstrap-server localhost:29092 --list
```

### Create a Topic
```bash
kafka-topics.sh --bootstrap-server localhost:29092 \
  --create \
  --topic my-topic \
  --partitions 3 \
  --replication-factor 3
```

### Describe a Topic
```bash
kafka-topics.sh --bootstrap-server localhost:29092 \
  --describe \
  --topic my-topic
```

### Produce Messages (Console)
```bash
kafka-console-producer.sh --bootstrap-server localhost:29092 --topic my-topic
# Type your messages, press Enter to send, Ctrl+C to exit
```

### Consume Messages (Console)
```bash
# From beginning
kafka-console-consumer.sh --bootstrap-server localhost:29092 \
  --topic my-topic \
  --from-beginning

# From latest
kafka-console-consumer.sh --bootstrap-server localhost:29092 --topic my-topic
```

### Check Consumer Group Status
```bash
kafka-consumer-groups.sh --bootstrap-server localhost:29092 --list

kafka-consumer-groups.sh --bootstrap-server localhost:29092 \
  --describe \
  --group my-consumer-group
```

### Delete a Topic
```bash
kafka-topics.sh --bootstrap-server localhost:29092 \
  --delete \
  --topic my-topic
```

### Verify KRaft Quorum Health
```bash
kafka-broker-api-versions.sh --bootstrap-server localhost:29092
kafka-broker-api-versions.sh --bootstrap-server localhost:39092
kafka-broker-api-versions.sh --bootstrap-server localhost:49092
```

## Monitoring & UI

### Kafka UI Dashboard (Optional)
```bash
docker compose --profile ui up -d
# Access at http://localhost:8080
```

Features:
- View broker status, metrics, and logs
- Monitor topics, partitions, and replication
- Inspect consumer groups and lag
- Browse messages in topics (with filters)
- Create/delete topics via UI

### JMX Monitoring Ports

| Node | JMX Port | Use Case |
|------|----------|----------|
| kafka-1 | localhost:9991 | Prometheus, JConsole, VisualVM |
| kafka-2 | localhost:9992 | Prometheus, JConsole, VisualVM |
| kafka-3 | localhost:9993 | Prometheus, JConsole, VisualVM |

Example JMX URL for JConsole:
```
service:jmx:rmi:///jndi/rmi://localhost:9991/jmxrmi
```

## Configuration Details

### Key Environment Variables

| Variable | Value | Purpose |
|----------|-------|---------|
| `KAFKA_PROCESS_ROLES` | `broker,controller` | KRaft mode: combined roles |
| `KAFKA_AUTO_CREATE_TOPICS_ENABLE` | `false` | Prevent accidental topic creation |
| `KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS` | `0` | Faster consumer group testing |
| `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR` | `3` | HA for consumer offset storage |
| `KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR` | `3` | HA for transaction logs |
| `KAFKA_TRANSACTION_STATE_LOG_MIN_ISR` | `2` | Require 2 in-sync replicas |
| `KAFKA_MIN_INSYNC_REPLICAS` | `2` | Default for custom topics |

### Health Check Configuration

All brokers include Docker health checks:

```yaml
healthcheck:
  test: ["CMD-SHELL", "kafka-broker-api-versions.sh --bootstrap-server localhost:9092 || exit 1"]
  interval: 10s
  timeout: 5s
  retries: 5
  start_period: 45s
```

## Troubleshooting

### Brokers Not Becoming Healthy

```bash
# View broker logs
docker compose logs kafka-1
docker compose logs kafka-2
docker compose logs kafka-3

# Check status
docker compose ps

# KRaft quorum election takes 30-45 seconds on first startup
# Wait 2-3 minutes before restarting
docker compose restart kafka-1 kafka-2 kafka-3
```

### Cannot Connect from Spring Boot

```bash
# Step 1: Verify brokers are healthy
docker compose ps

# Step 2: Test connection
kafka-broker-api-versions.sh --bootstrap-server localhost:29092

# Step 3: Check logs
docker compose logs kafka-1

# Step 4: Verify ports are accessible
lsof -i :29092
```

### Topic Creation Fails

```bash
# Check if KAFKA_AUTO_CREATE_TOPICS_ENABLE is false
docker exec kafka-1 kafka-broker-api-versions.sh --bootstrap-server localhost:9092

# Create topic explicitly
kafka-topics.sh --bootstrap-server localhost:29092 \
  --create \
  --topic my-topic \
  --partitions 3 \
  --replication-factor 3
```

### Reset Cluster State

```bash
# WARNING: This removes all data
docker compose down -v

# Restart
docker compose up -d

# Wait for brokers to become healthy (2-3 minutes)
watch docker compose ps
```

## Pro Tips

### 1. Generate Your Own Cluster ID

```bash
kafka-storage.sh random-uuid
# Output: LXDGBDC5R36VPbXmM89oUg
```

### 2. Resource Allocation (Docker Desktop)

This 3-node cluster requires:
- CPU: 2-3 cores recommended
- Memory: 4-7 GB recommended
- Disk: 10-30 GB (grows with message volume)

Adjust in Docker Desktop → Settings → Resources.

### 3. Team Environment: Use .env File

```bash
# Create .env file
KAFKA_VERSION=4.3.0
KAFKA_CLUSTER_ID=LXDGBDC5R36VPbXmM89oUg
COMPOSE_PROJECT_NAME=kafka-dev
```

Reference in docker-compose.yml:
```yaml
image: apache/kafka:${KAFKA_VERSION}
```

### 4. Topic Management Best Practices

Since `KAFKA_AUTO_CREATE_TOPICS_ENABLE=false`, always create topics explicitly:

```bash
kafka-topics.sh --bootstrap-server localhost:29092 \
  --create \
  --topic my-topic \
  --partitions 3 \
  --replication-factor 3
```

## Official Resources

- [apache/kafka on Docker Hub](https://hub.docker.com/r/apache/kafka) — Verify available image tags
- [Apache Kafka Downloads](https://kafka.apache.org/downloads) — CLI tools & source
- [Kafka KRaft Documentation](https://kafka.apache.org/documentation/#kraft) — KRaft mode deep dive
- [Kafka UI Project](https://github.com/provectus/kafka-ui) — Web dashboard source

## Notes

- **KRaft Mode**: No ZooKeeper dependency — Kafka handles consensus internally via Raft
- **Persistence**: Data persists in Docker named volumes (kafka-data-1/2/3)
- **Development Optimized**: Settings tuned for local testing, not production throughput
- **Production Ready**: Can be extended with SASL/SSL and monitoring for production deployments
- **Security**: Uses PLAINTEXT protocol. Add SASL/SSL for production environments
- **Version Pinning**: Always pin apache/kafka:<version> — never use latest in production
