# Configuration

The `config.json` file in the root directory controls how Simple Kafka UI connects to your Kafka cluster.

## Basic Configuration Structure

```json
{
  "clientId": "simple-kafka-ui",
  "brokers": ["localhost:9092"],
  "connectionTimeout": 5000,
  "ssl": false,
  "sasl": {
    "mechanism": "plain",
    "username": "your_username",
    "password": "your_password"
  }
}
```

## Configuration Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `clientId` | string | Yes | `"simple-kafka-ui"` | Kafka client identifier |
| `brokers` | array | Yes | - | Array of broker addresses |
| `connectionTimeout` | number | No | `5000` | Connection timeout in milliseconds |
| `authenticationTimeout` | number | No | `10000` | SASL authentication timeout |
| `reauthenticationThreshold` | number | No | `10000` | SASL reauthentication threshold |
| `ssl` | boolean | No | `false` | Enable TLS encryption |
| `sasl` | object | No | - | SASL authentication configuration |

## Environment Examples

### Local Development (No Authentication)

```json
{
  "clientId": "simple-kafka-ui",
  "brokers": ["kafka:9092", "localhost:29092"],
  "connectionTimeout": 5000
}
```

### Local Development with SASL Plain

```json
{
  "clientId": "simple-kafka-ui",
  "brokers": ["localhost:9092"],
  "connectionTimeout": 5000,
  "sasl": {
    "mechanism": "plain",
    "username": "alice",
    "password": "alice-secret"
  }
}
```

### Confluent Cloud

```json
{
  "clientId": "simple-kafka-ui",
  "brokers": ["<cluster-id>.us-central1.gcp.confluent.cloud:9092"],
  "connectionTimeout": 5000,
  "ssl": true,
  "sasl": {
    "mechanism": "plain",
    "username": "<api-key>",
    "password": "<api-secret>"
  }
}
```

### CloudKarafka

```json
{
  "clientId": "simple-kafka-ui",
  "brokers": ["ark-01.srvs.cloudkafka.com:9094"],
  "authenticationTimeout": 10000,
  "reauthenticationThreshold": 10000,
  "ssl": true,
  "sasl": {
    "mechanism": "scram-sha-256",
    "username": "your_username",
    "password": "your_password"
  }
}
```

### AWS MSK with IAM

```json
{
  "clientId": "simple-kafka-ui",
  "brokers": ["b-1.msk-cluster.kafka.region.amazonaws.com:9098"],
  "ssl": true,
  "sasl": {
    "mechanism": "aws-iam",
    "authorizationIdentity": "arn:aws:sts::account:assumed-role/role-name/session-name"
  }
}
```

## SASL Mechanisms

Simple Kafka UI supports various SASL mechanisms:

- **`plain`**: Simple username/password authentication
- **`scram-sha-256`**: Salted Challenge Response Authentication Mechanism
- **`scram-sha-512`**: SCRAM with SHA-512
- **`aws-iam`**: AWS IAM-based authentication for MSK

## SSL Configuration

When `ssl: true` is set, the connection uses TLS encryption. Additional SSL options can be configured:

```json
{
  "ssl": {
    "rejectUnauthorized": false,
    "ca": "<certificate-authority-cert>",
    "cert": "<client-certificate>",
    "key": "<client-private-key>"
  }
}
```

## Configuration Best Practices

1. **Environment Variables**: For production, use environment variables instead of hardcoded values
2. **Secrets Management**: Store sensitive credentials in secure vaults, not in config files
3. **Connection Pooling**: Use appropriate timeout values for your network conditions
4. **SSL Verification**: In production, always use `rejectUnauthorized: true` for SSL connections

## Troubleshooting Configuration

- **Connection Timeout**: Increase `connectionTimeout` for slow networks
- **Authentication Failures**: Verify SASL mechanism matches your Kafka setup
- **SSL Issues**: Check certificate validity and network policies
- **Broker Connectivity**: Ensure broker addresses are reachable from the UI container