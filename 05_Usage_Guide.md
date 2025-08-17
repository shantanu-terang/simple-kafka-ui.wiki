# Usage Guide

This guide walks you through the main features and workflows of Simple Kafka UI.

## Interface Overview

The Simple Kafka UI interface consists of:
- **Header**: Theme toggle, connection status, and main navigation
- **Sidebar**: Topic list and management controls  
- **Main Panel**: Message explorer, real-time streaming, and production tools
- **Tab System**: Multi-topic workflow management

## Working with Topics

### Viewing Topics
1. Topics appear automatically in the left sidebar
2. Click any topic name to open it in a new tab
3. Use the search bar to filter topics by name

### Creating Topics
1. Click the **"Create Topic"** button in the sidebar
2. Fill in the topic details:
   - **Topic Name**: Unique identifier for the topic
   - **Partitions**: Number of partitions (default: 1)
   - **Replication Factor**: Number of replicas (default: 1)
3. Click **"Create"** to submit

### Topic Information
Each topic tab displays:
- Partition count and current offsets
- Consumer group information
- Real-time message count

## Message Exploration

### Browsing Messages
1. Select a topic from the sidebar
2. Choose a partition from the dropdown (or "All Partitions")
3. Click **"Load Messages"** to fetch the latest messages
4. Use pagination controls to navigate through message history

### Message Details
Each message shows:
- **Offset**: Position in the partition
- **Partition**: Which partition the message belongs to
- **Timestamp**: When the message was produced
- **Headers**: Key-value metadata
- **Payload**: Message content with JSON formatting

### Search and Filtering
- **Search Bar**: Fuzzy search across message content
- **Partition Filter**: View messages from specific partitions only
- **Real-time Toggle**: Enable live message streaming

## Real-time Streaming

### Enabling Real-time Mode
1. Open a topic tab
2. Toggle the **"Realtime Messages"** switch
3. New messages will appear automatically as they're produced

### Managing Streaming
- **Multiple Topics**: Enable real-time on multiple tabs simultaneously
- **Connection Status**: Monitor WebSocket connection in the header
- **Performance**: Streaming automatically handles backpressure

### Best Practices
- Use real-time mode for active debugging sessions
- Disable when not needed to reduce resource usage
- Monitor connection stability for reliable streaming

## Message Production

### Sending Messages
1. Click **"Produce Message"** in any topic tab
2. Fill in the message details:
   - **Topic**: Pre-selected from current tab
   - **Partition**: Choose specific partition or let Kafka decide
   - **Message**: JSON payload content
   - **Headers**: Optional key-value pairs
3. Click **"Send"** to publish the message

### Message Templates
Save time with common message patterns:
- Use previous messages as templates
- Copy/paste from external sources
- Validate JSON before sending

### Advanced Production
- **Custom Partitioning**: Direct messages to specific partitions
- **Header Management**: Add metadata for message routing
- **Batch Operations**: Send multiple messages in sequence

## Tab Management

### Working with Multiple Topics
- **Opening Tabs**: Click topic names to open new tabs
- **Switching Tabs**: Click tab headers to navigate
- **Closing Tabs**: Use the 'x' button on each tab

### Tab State Management
Each tab maintains independent state:
- Current page and message cache
- Search queries and filters  
- Real-time streaming status
- Expanded message details

## Theme and Preferences

### Theme Toggle
- **Dark Mode**: Optimized for low-light environments
- **Light Mode**: Better for bright workspaces
- **Persistence**: Theme preference is saved locally

### UI Customization
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Message Formatting**: Automatic JSON pretty-printing
- **Loading Indicators**: Clear feedback during operations

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + T` | Create new topic |
| `Ctrl/Cmd + P` | Produce message |
| `Ctrl/Cmd + R` | Toggle real-time mode |
| `Ctrl/Cmd + F` | Focus search bar |
| `Escape` | Close modals |

## Performance Tips

### Large Topics
- Use partition filtering to reduce data load
- Disable real-time mode when browsing history
- Navigate with pagination instead of loading all messages

### Network Optimization
- Configure appropriate timeouts in `config.json`
- Use real-time streaming selectively
- Monitor connection status for stability

### Resource Management
- Close unused tabs to free memory
- Refresh page if performance degrades
- Monitor browser developer tools for issues

## Common Workflows

### Debugging Message Flow
1. Enable real-time mode on consumer topic
2. Produce test message to source topic
3. Watch message propagation in real-time
4. Verify message format and headers

### Topic Management
1. Create topic with appropriate partitions
2. Produce test messages to verify setup
3. Monitor consumer groups and offsets
4. Adjust configuration as needed

### Development Testing
1. Set up local Kafka with Docker Compose
2. Create test topics for your application
3. Use message production for integration testing
4. Monitor real-time message flow during development