# Project Overview

**Simple Kafka UI** is a **lightweight**, **developer-centric** web interface for managing Apache Kafka clusters in local and cloud environments. v2 introduces:
- A **full-stack** rewrite with Node.js/Express backend and React+TypeScript frontend  
- **Socket.IO**–powered real-time streaming  
- Multi-environment **Docker Compose** orchestration  
- Pluggable **SASL** authentication  

Purpose-built for local development, debugging, and rapid prototyping, Simple Kafka UI delivers a minimal learning curve with maximum flexibility.

## Architecture

Simple Kafka UI v2 follows a modern full-stack architecture:

### Backend (Node.js/Express)
- **Express.js** server handling REST API endpoints
- **KafkaJS** for pure JavaScript Kafka client operations
- **Socket.IO** for real-time bidirectional communication
- **Child processes** for isolated Kafka operations to prevent blocking

### Frontend (React + TypeScript)
- **React 19** with latest concurrent features
- **TypeScript** for type-safe development
- **Vite** as the build tool for lightning-fast development
- **Zustand** for lightweight state management
- **Socket.IO Client** for real-time message streaming

### Key Design Principles
- **Developer Experience First**: Minimal setup, maximum functionality
- **Real-time by Default**: Live streaming capabilities built-in
- **Configuration Flexibility**: Support for multiple Kafka environments
- **Container-Native**: Docker-first deployment strategy