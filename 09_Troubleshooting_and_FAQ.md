# Troubleshooting & FAQ

This guide helps you resolve common issues and answers frequently asked questions about Simple Kafka UI.

## Common Issues

### Connection Problems

**Issue**: UI shows "Connection Failed" or no topics appear
**Solutions**:
1. **Check config.json**: Verify broker addresses match your Kafka setup
   ```json
   {
     "brokers": ["localhost:29092"]  // For Docker Compose
   }
   ```
2. **Network connectivity**: Ensure Kafka brokers are accessible from the UI container
3. **Authentication**: Verify SASL credentials if using authenticated Kafka
4. **SSL configuration**: Check SSL settings for encrypted connections

**Issue**: "ENOTFOUND" or "ECONNREFUSED" errors
**Solutions**:
1. **Docker network**: Use service names (`kafka:9092`) instead of `localhost` in containerized setups
2. **Port mapping**: Verify Docker port mappings match your configuration
3. **Firewall**: Check if ports are blocked by firewall rules
4. **Kafka startup**: Ensure Kafka is fully started before connecting UI

### Real-time Streaming Issues

**Issue**: Real-time messages not appearing
**Solutions**:
1. **WebSocket connection**: Check browser DevTools Network tab for WebSocket errors
2. **Topic activity**: Verify messages are actually being produced to the topic
3. **Browser compatibility**: Ensure browser supports WebSocket connections
4. **Network proxies**: Configure proxies to allow WebSocket connections

**Issue**: Real-time streaming stops unexpectedly
**Solutions**:
1. **Connection stability**: Monitor network connection stability
2. **Memory usage**: Check if browser/container is running out of memory
3. **Kafka consumer lag**: Verify Kafka broker performance
4. **Restart streaming**: Toggle real-time mode off and on

### Performance Issues

**Issue**: UI is slow or unresponsive
**Solutions**:
1. **Large topics**: Use partition filtering to reduce data load
2. **Memory usage**: Restart browser or container if memory usage is high
3. **Network latency**: Check network connection to Kafka brokers
4. **Browser cache**: Clear browser cache and reload page

**Issue**: High memory usage
**Solutions**:
1. **Close unused tabs**: Close topic tabs you're not actively using
2. **Disable real-time**: Turn off real-time streaming for inactive topics
3. **Refresh page**: Reload the page to clear accumulated state
4. **Increase container memory**: Allocate more memory to Docker container

### Docker Issues

**Issue**: Docker build fails
**Solutions**:
1. **Multi-arch support**: Ensure Docker buildx is configured for your architecture
2. **Node.js version**: Verify Node.js 22+ is available in your environment
3. **Network access**: Check internet connectivity for package downloads
4. **Disk space**: Ensure sufficient disk space for build process

**Issue**: Docker Compose stack won't start
**Solutions**:
1. **Port conflicts**: Check if ports 2181, 9092, 29092, 3000 are available
2. **Data directories**: Create kafka_data directories with proper permissions:
   ```bash
   mkdir -p kafka_data/{zookeeper,kafka}/data
   sudo chown -R 1000:1000 kafka_data
   ```
3. **Previous containers**: Remove old containers: `docker compose down -v`
4. **Resource limits**: Ensure sufficient CPU and memory available

## Frequently Asked Questions

### General Usage

**Q: Can I use Simple Kafka UI in production?**
A: Simple Kafka UI is designed for local development and testing. For production Kafka management, consider enterprise solutions like Confluent Control Center or Kafdrop.

**Q: Does Simple Kafka UI support multiple Kafka clusters?**
A: Currently, Simple Kafka UI connects to one cluster per instance. You can run multiple instances with different configurations for multiple clusters.

**Q: What Kafka versions are supported?**
A: Simple Kafka UI uses KafkaJS, which supports Kafka 0.10.1+. It's tested with Kafka 2.x and 3.x.

### Configuration

**Q: How do I connect to Kafka with SSL/TLS?**
A: Set `ssl: true` in config.json and provide certificate details if needed:
```json
{
  "ssl": true,
  "sasl": {
    "mechanism": "plain",
    "username": "your-username",
    "password": "your-password"
  }
}
```

**Q: Can I use environment variables instead of config.json?**
A: Currently, configuration is file-based. Environment variable support is planned for future releases.

**Q: How do I configure for Confluent Cloud?**
A: Use this configuration template:
```json
{
  "clientId": "simple-kafka-ui",
  "brokers": ["<cluster>.region.gcp.confluent.cloud:9092"],
  "ssl": true,
  "sasl": {
    "mechanism": "plain",
    "username": "<api-key>",
    "password": "<api-secret>"
  }
}
```

### Features

**Q: Can I delete topics through the UI?**
A: Topic deletion is not currently implemented in the UI for safety reasons. Use Kafka admin tools or add the feature through contribution.

**Q: How do I export messages?**
A: Message export functionality is planned for future releases. Currently, you can copy message content manually.

**Q: Can I view message schemas?**
A: Schema Registry support is on the roadmap. Currently, messages are displayed as plain text/JSON.

**Q: How many messages can I view at once?**
A: The UI uses pagination to handle large datasets efficiently. Default page size is configurable in the code.

### Development

**Q: How do I add new features?**
A: See the [Development & Contribution guide](07_Development_and_Contribution) for detailed instructions on setting up a development environment and contributing.

**Q: Can I customize the UI theme?**
A: The UI supports light/dark themes. Custom themes can be added by modifying the CSS variables in the frontend code.

**Q: How do I debug API issues?**
A: Check browser DevTools Network tab for API calls, and review backend logs for detailed error messages.

## Error Messages

### Backend Errors

**Error**: `"Kafka connection timeout"`
**Solution**: Increase `connectionTimeout` in config.json or check network connectivity

**Error**: `"SASL authentication failed"`
**Solution**: Verify username/password and SASL mechanism in configuration

**Error**: `"Topic not found"`
**Solution**: Ensure topic exists or has been created properly

**Error**: `"Insufficient permissions"`
**Solution**: Check Kafka ACLs and user permissions for topic operations

### Frontend Errors

**Error**: "Failed to fetch topics"
**Solution**: Check backend connectivity and Kafka configuration

**Error**: "WebSocket connection failed"
**Solution**: Verify WebSocket support and network configuration

**Error**: "Real-time streaming unavailable"
**Solution**: Check Socket.IO connection and backend status

## Getting Help

### Log Collection

When reporting issues, include:

1. **Backend logs**:
   ```bash
   docker logs <container-name>
   ```

2. **Browser console logs**:
   - Open DevTools (F12)
   - Check Console and Network tabs
   - Include any error messages

3. **Configuration**:
   - Share config.json (remove sensitive data)
   - Include Docker Compose setup if applicable

4. **Environment details**:
   - Operating system and version
   - Docker version
   - Browser type and version
   - Kafka version and setup

### Support Channels

1. **GitHub Issues**: Report bugs and feature requests
2. **GitHub Discussions**: Ask questions and share experiences
3. **Documentation**: Check this wiki for updated information
4. **Code Review**: Submit pull requests for fixes

### Diagnostic Commands

**Check Kafka connectivity**:
```bash
# Test broker connectivity
telnet localhost 29092

# List topics using Kafka tools
kafka-topics.sh --bootstrap-server localhost:29092 --list
```

**Check Docker health**:
```bash
# Container status
docker ps

# Container logs
docker logs kafka-ui

# Resource usage
docker stats
```

**Check network configuration**:
```bash
# Port availability
netstat -tuln | grep -E '(2181|9092|29092|3000)'

# Docker network
docker network ls
docker network inspect simple-kafka-ui_default
```

Remember: When in doubt, restart the Docker stack with `docker compose down -v && docker compose up` to ensure a clean state.