# Quick Start

## Prerequisites
- Docker and Docker Compose installed
- Git for cloning the repository
- (Optional) Node.js 22+ for local development

## Method 1: Docker Compose (Recommended)

Get everything running in under 60 seconds:

```bash
# Clone the repository
git clone https://github.com/shantanu-terang/simple-kafka-ui.git
cd simple-kafka-ui

# Start Zookeeper + Kafka + UI
docker compose up
```

**Access the UI**: http://localhost:3000

This method includes:
- Zookeeper on port 2181
- Kafka broker on ports 9092 (internal) and 29092 (external)
- Simple Kafka UI on port 3000

## Method 2: Connect to Existing Kafka

If you already have a Kafka cluster running:

```bash
# Clone and configure
git clone https://github.com/shantanu-terang/simple-kafka-ui.git
cd simple-kafka-ui

# Create configuration
cp config.json.example config.json
# Edit config.json with your Kafka broker details

# Run the UI only
docker run -p 3000:3000 \
  -v $(pwd)/config.json:/app/config.json \
  shantanuterang/simple-kafka-ui
```

**Access the UI**: http://localhost:3000

## Method 3: Development Mode

For contributors and local development:

```bash
# Clone repository
git clone https://github.com/shantanu-terang/simple-kafka-ui.git
cd simple-kafka-ui

# Start development environment
docker compose -f docker-compose.dev.yml up
```

This provides:
- **Frontend**: http://localhost:5173 (Vite dev server with hot reload)
- **Backend**: http://localhost:3000 (Node.js with nodemon)
- Full Kafka stack for testing

## Method 4: Using Docker Hub Image

```bash
# Pull and run the latest image
docker run -p 3000:3000 \
  -v $(pwd)/config.json:/app/config.json \
  shantanuterang/simple-kafka-ui:latest
```

## Verification

Once running, you should see:
1. **UI Loading**: The Simple Kafka UI interface at your chosen port
2. **Connection Status**: Green indicator showing Kafka connection
3. **Topics List**: Sidebar showing available topics (or empty if none exist)

## Next Steps

- [Configure your Kafka connection](04-configuration.md)
- [Learn about available features](02-features.md)
- [Follow the usage guide](05-usage-guide.md)