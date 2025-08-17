# API Reference

Simple Kafka UI provides a RESTful API for managing Kafka topics and messages, plus real-time WebSocket communication for streaming functionality.

## Base URL
```
http://localhost:3000/api
```

## Authentication
Currently, Simple Kafka UI does not implement API authentication. Access control should be handled at the network/infrastructure level.

## REST API Endpoints

### Topics

#### Get All Topics
```http
GET /api/topics
```

**Description**: Retrieves a list of all available Kafka topics.

**Response**:
```json
{
  "success": true,
  "result": ["topic-1", "topic-2", "topic-3"],
  "type": "topics"
}
```

**Error Response**:
```json
{
  "success": false,
  "message": "Connection failed",
  "result": null,
  "type": "topics"
}
```

#### Get Topic Offsets
```http
GET /api/topics/{topic}/offsets
```

**Description**: Retrieves partition offset information for a specific topic.

**Parameters**:
- `topic` (path): Topic name

**Response**:
```json
{
  "success": true,
  "result": [
    {
      "partition": 0,
      "offset": "1000",
      "high": "1000",
      "low": "0"
    }
  ],
  "type": "offsets"
}
```

#### Create Topic
```http
POST /api/topics
```

**Description**: Creates a new Kafka topic.

**Request Body**:
```json
{
  "name": "new-topic",
  "numPartitions": 3,
  "replicationFactor": 1
}
```

**Response**:
```json
{
  "success": true,
  "result": true,
  "type": "createTopic"
}
```

#### Get Topic Details
```http
GET /api/topics/{topic}/details
```

**Description**: Retrieves detailed information about a topic, including consumer groups.

**Parameters**:
- `topic` (path): Topic name

**Response**:
```json
{
  "success": true,
  "result": [
    {
      "groupId": "consumer-group-1",
      "state": "Stable",
      "protocolType": "consumer",
      "members": [
        {
          "memberId": "consumer-1",
          "clientId": "kafka-client",
          "clientHost": "/192.168.1.100",
          "memberMetadata": {
            "topics": ["topic-1"]
          }
        }
      ]
    }
  ],
  "type": "topicDetails"
}
```

### Messages

#### Produce Message
```http
POST /api/topics/{topic}/messages
```

**Description**: Produces a message to the specified topic.

**Parameters**:
- `topic` (path): Topic name

**Request Body**:
```json
{
  "message": "{\"key\": \"value\", \"timestamp\": \"2025-01-01T00:00:00Z\"}",
  "partition": 0,
  "headers": {
    "Content-Type": "application/json",
    "Source": "simple-kafka-ui"
  }
}
```

**Response**:
```json
{
  "success": true,
  "result": [
    {
      "topicName": "topic-1",
      "partition": 0,
      "errorCode": 0,
      "baseOffset": "1001",
      "logAppendTime": "1640995200000",
      "logStartOffset": "0"
    }
  ],
  "type": "produce"
}
```

## WebSocket API (Socket.IO)

Simple Kafka UI uses Socket.IO for real-time communication. Connect to the WebSocket endpoint:

```javascript
import io from 'socket.io-client';
const socket = io('http://localhost:3000');
```

### Events

#### Connection Events

**Client → Server: Connection**
```javascript
socket.on('connect', () => {
  console.log('Connected to Simple Kafka UI');
});
```

**Server → Client: Welcome**
```javascript
socket.on('welcome', (data) => {
  console.log('Socket ID:', data.id);
});
```

#### Real-time Message Streaming

**Client → Server: Enable Real-time**
```javascript
socket.emit('realtime', {
  id: socket.id,
  topics: ['topic-1', 'topic-2']
});
```

**Parameters**:
- `id`: Socket connection ID
- `topics`: Array of topic names to stream from

**Server → Client: Real-time Message**
```javascript
socket.on('realtime', (data) => {
  console.log('New message:', data);
});
```

**Response Data**:
```json
{
  "topic": "topic-1",
  "data": {
    "offset": 1002,
    "partition": 0,
    "timestamp": "2025-01-01T12:00:00.000Z",
    "value": "{\"message\": \"Hello, World!\"}",
    "headers": {}
  }
}
```

#### Message List Fetching

**Client → Server: List Messages**
```javascript
socket.emit('list_messages', {
  id: socket.id,
  topic: 'topic-1',
  startOffset: 0,
  endOffset: 100,
  partition: 0,
  page: 1
});
```

**Parameters**:
- `id`: Socket connection ID
- `topic`: Topic name
- `startOffset`: Starting offset for message range
- `endOffset`: Ending offset for message range  
- `partition`: Partition number
- `page`: Page number for pagination

**Server → Client: Messages Response**
```javascript
socket.on('list_messages', (data) => {
  console.log('Messages:', data);
});
```

**Response Data**:
```json
{
  "topic": "topic-1",
  "data": {
    "offset": 1000,
    "partition": 0,
    "timestamp": "2025-01-01T10:30:00.000Z",
    "value": "{\"user\": \"john\", \"action\": \"login\"}",
    "headers": {
      "trace-id": "abc-123"
    }
  }
}
```

#### Disconnection

**Client → Server: Disconnect**
```javascript
socket.on('disconnect', (reason) => {
  console.log('Disconnected:', reason);
});
```

## Error Handling

### HTTP Errors

All API endpoints follow a consistent error response format:

```json
{
  "success": false,
  "message": "Error description",
  "result": null,
  "type": "operation_type"
}
```

**Common HTTP Status Codes**:
- `200`: Success
- `201`: Created (for topic/message creation)
- `400`: Bad Request (invalid parameters)
- `500`: Internal Server Error (Kafka connection issues)

### WebSocket Errors

WebSocket errors are handled through Socket.IO's built-in error events:

```javascript
socket.on('error', (error) => {
  console.error('Socket error:', error);
});

socket.on('connect_error', (error) => {
  console.error('Connection error:', error);
});
```

## Rate Limiting

Currently, Simple Kafka UI does not implement rate limiting. For production deployments, consider implementing rate limiting at the reverse proxy level.

## Message Formats

### Kafka Message Structure
```json
{
  "offset": 1000,
  "partition": 0,
  "timestamp": "2025-01-01T12:00:00.000Z",
  "key": null,
  "value": "{\"data\": \"message content\"}",
  "headers": {
    "header-key": "header-value"
  }
}
```

### Topic Configuration
```json
{
  "name": "topic-name",
  "numPartitions": 1,
  "replicationFactor": 1,
  "configs": {
    "retention.ms": "604800000"
  }
}
```

## SDKs and Client Libraries

While Simple Kafka UI doesn't provide official SDKs, you can interact with the API using standard HTTP clients:

### JavaScript/Node.js
```javascript
// Using fetch API
const response = await fetch('http://localhost:3000/api/topics');
const topics = await response.json();

// Using Socket.IO
import io from 'socket.io-client';
const socket = io('http://localhost:3000');
```

### Python
```python
import requests
import socketio

# HTTP API
response = requests.get('http://localhost:3000/api/topics')
topics = response.json()

# WebSocket
sio = socketio.Client()
sio.connect('http://localhost:3000')
```

### cURL
```bash
# Get topics
curl -X GET http://localhost:3000/api/topics

# Create topic  
curl -X POST http://localhost:3000/api/topics \
  -H "Content-Type: application/json" \
  -d '{"name": "test-topic", "numPartitions": 1}'

# Produce message
curl -X POST http://localhost:3000/api/topics/test-topic/messages \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello World", "partition": 0}'
```

## API Versioning

Currently, Simple Kafka UI uses a single API version. Future versions will include versioning in the URL path:

```
/api/v1/topics
/api/v2/topics
```