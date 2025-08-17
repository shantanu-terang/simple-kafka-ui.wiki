# Docker Deployment

Simple Kafka UI is designed with Docker-first deployment in mind, offering multiple deployment strategies to suit different environments.

## Multi-stage Docker Build

The project uses a sophisticated multi-stage build process for optimal image size and performance:

```dockerfile
# Stage 1: Build frontend
FROM node:22.17.1-alpine AS frontend-build
WORKDIR /app/frontend
COPY src/frontend/package*.json ./
RUN npm install
COPY src/frontend/ .
RUN npm run build

# Stage 2: Backend setup  
FROM node:22.17.1-alpine AS backend
WORKDIR /app/backend
COPY src/backend/package*.json ./
RUN npm install --production
COPY src/backend/ .
COPY --from=frontend-build /app/frontend/dist ./public

EXPOSE 3000
CMD ["npm", "start"]
```

### Build Benefits
- **Smaller Image Size**: Frontend build artifacts only, no dev dependencies
- **Security**: Minimal attack surface with production-only dependencies
- **Performance**: Optimized static assets served by Express
- **Multi-arch Support**: Compatible with AMD64 and ARM64 architectures

## Docker Compose Orchestration

### Production Stack (`docker-compose.yml`)

Complete Kafka ecosystem in one command:

```yaml
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:7.2.15
    ports: ["2181:2181"]
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    volumes:
      - ./kafka_data/zookeeper/data:/var/lib/zookeeper/data

  kafka:
    image: confluentinc/cp-kafka:7.2.15  
    depends_on: [zookeeper]
    ports: ["9092:9092", "29092:29092"]
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_LISTENERS: INTERNAL://0.0.0.0:9092,EXTERNAL://0.0.0.0:29092
      KAFKA_ADVERTISED_LISTENERS: INTERNAL://kafka:9092,EXTERNAL://localhost:29092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: INTERNAL:PLAINTEXT,EXTERNAL:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: INTERNAL
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "true"
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    volumes:
      - ./kafka_data/kafka/data:/var/lib/kafka/data

  kafka-ui:
    build: .
    depends_on: [kafka, zookeeper]
    ports: ["3000:3000"]
    volumes:
      - ./config.json:/app/config.json
```

### Development Stack (`docker-compose.dev.yml`)

Development environment with hot reload:
- Frontend Vite server with HMR
- Backend with nodemon auto-restart
- Volume mounts for live code editing

## Deployment Strategies

### Standalone Deployment

Run only the UI against existing Kafka:

```bash
# Using Docker Hub image
docker run -p 3000:3000 \
  -v $(pwd)/config.json:/app/config.json \
  shantanuterang/simple-kafka-ui:latest

# Using local build
docker build -t simple-kafka-ui .
docker run -p 3000:3000 \
  -v $(pwd)/config.json:/app/config.json \
  simple-kafka-ui
```

### Kubernetes Deployment

Example Kubernetes manifests:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: simple-kafka-ui
spec:
  replicas: 1
  selector:
    matchLabels:
      app: simple-kafka-ui
  template:
    metadata:
      labels:
        app: simple-kafka-ui
    spec:
      containers:
      - name: simple-kafka-ui
        image: shantanuterang/simple-kafka-ui:latest
        ports:
        - containerPort: 3000
        volumeMounts:
        - name: config
          mountPath: /app/config.json
          subPath: config.json
      volumes:
      - name: config
        configMap:
          name: kafka-ui-config

---
apiVersion: v1
kind: Service
metadata:
  name: simple-kafka-ui
spec:
  selector:
    app: simple-kafka-ui
  ports:
  - port: 80
    targetPort: 3000
  type: LoadBalancer
```

### Docker Swarm Deployment

```yaml
version: '3.8'
services:
  kafka-ui:
    image: shantanuterang/simple-kafka-ui:latest
    ports:
      - "3000:3000"
    configs:
      - source: kafka-config
        target: /app/config.json
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure

configs:
  kafka-config:
    external: true
```

## Environment Configuration

### Docker Environment Variables

Pass configuration via environment variables:

```bash
docker run -p 3000:3000 \
  -e KAFKA_BROKERS="broker1:9092,broker2:9092" \
  -e KAFKA_CLIENT_ID="simple-kafka-ui" \
  -e KAFKA_SSL_ENABLED="true" \
  shantanuterang/simple-kafka-ui
```

### Volume Mounting

Mount configuration and data directories:

```bash
docker run -p 3000:3000 \
  -v $(pwd)/config.json:/app/config.json:ro \
  -v kafka-ui-data:/app/data \
  shantanuterang/simple-kafka-ui
```

## Production Considerations

### Resource Requirements

**Minimum Resources:**
- CPU: 0.5 cores
- Memory: 512MB RAM  
- Storage: 1GB (for logs and cache)

**Recommended Resources:**
- CPU: 1-2 cores
- Memory: 1-2GB RAM
- Storage: 5GB SSD

### Security Best Practices

1. **Secrets Management**: Use Docker secrets or external secret managers
2. **Network Isolation**: Run in private networks with proper firewall rules
3. **SSL/TLS**: Always use encrypted connections to Kafka in production
4. **User Permissions**: Run containers as non-root users
5. **Image Scanning**: Regularly scan images for vulnerabilities

### Monitoring and Logging

```yaml
services:
  kafka-ui:
    image: shantanuterang/simple-kafka-ui
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000"]
      interval: 30s
      timeout: 10s
      retries: 3
```

### Scaling Considerations

- **Stateless Design**: Multiple instances can run behind a load balancer
- **Session Handling**: Real-time connections are tied to specific instances
- **Database**: Consider external state storage for multi-instance deployments

## CI/CD Integration

### GitHub Actions

Automated building and publishing:

```yaml
name: Build and Push Docker Image
on:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: docker/setup-buildx-action@v2
      - uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - uses: docker/build-push-action@v4
        with:
          push: true
          tags: shantanuterang/simple-kafka-ui:latest
```

### Build Optimization

- Use `.dockerignore` to exclude unnecessary files
- Multi-stage builds to minimize image size  
- Layer caching for faster builds
- Multi-architecture support for broad compatibility