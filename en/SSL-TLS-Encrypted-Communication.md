# SSL/TLS Encrypted Communication

This page explains how to configure and use SSL/TLS encrypted communication in Getty.

[中文](../SSL-TLS加密通信) | **English**

## Overview

Getty's SSL support is implemented via `SSLHandler` — plug-and-play: add it to the head of the pipeline and encryption/decryption happens automatically. Both AIO and NIO modes are supported.

## SSL Configuration

### SSLConfig

```java
SSLConfig sslConfig = new SSLConfig();

// Keystore (required)
sslConfig.setKeyFile("/path/to/keystore.jks");       // Keystore file path
sslConfig.setKeystorePassword("keystorePassword");    // Keystore password
sslConfig.setKeyPassword("keyPassword");              // Key entry password

// Truststore (optional, trusts all certificates when null)
sslConfig.setTrustFile("/path/to/truststore.jks");
sslConfig.setTrustPassword("trustPassword");

// Mode settings
sslConfig.setClientMode(false);              // false = server, true = client
sslConfig.setClientAuthRequired(false);      // Whether client certificates are required (server only)

// Protocol version (optional, defaults to TLSv1.2)
sslConfig.setProtocolVersion("TLSv1.2");
```

### SSLConfig Options

| Option | Type | Default | Description |
|--------|------|--------|------|
| `protocolVersion` | String | TLSv1.2 | SSL protocol version |
| `clientMode` | boolean | false | true = client mode, false = server mode |
| `keyFile` | String | — | Keystore file path (JKS format) |
| `keystorePassword` | String | — | Keystore access password |
| `keyPassword` | String | — | Key entry password |
| `trustFile` | String | null | Truststore file path; trusts all certificates when null |
| `trustPassword` | String | — | Truststore access password |
| `clientAuthRequired` | boolean | false | Whether to require client certificate authentication (server only) |

## Server SSL

```java
AioServerStarter server = new AioServerStarter(8888);
server.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    
    // SSL configuration (added to the very front of the pipeline)
    SSLConfig sslConfig = new SSLConfig();
    sslConfig.setKeyFile(getClass().getClassLoader().getResource("serverStore.jks").getPath());
    sslConfig.setKeyPassword("123456");
    sslConfig.setKeystorePassword("123456");
    sslConfig.setTrustFile(getClass().getClassLoader().getResource("serverStore.jks").getPath());
    sslConfig.setTrustPassword("123456");
    sslConfig.setClientMode(false);              // Server mode
    sslConfig.setClientAuthRequired(false);      // Client certificates not required
    
    // Add the SSL Handler to the head of the pipeline
    pipeline.addFirst(new SSLHandler(sslConfig));
    
    // Other handlers
    pipeline.addLast(new StringEncoder());
    pipeline.addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER));
    pipeline.addLast(new StringDecoder());
    pipeline.addLast(new MyBusinessHandler());
});
server.start();
```

## Client SSL

```java
AioClientStarter client = new AioClientStarter("127.0.0.1", 8888);
client.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    
    // SSL configuration
    SSLConfig sslConfig = new SSLConfig();
    sslConfig.setKeyFile(getClass().getClassLoader().getResource("clientStore.jks").getPath());
    sslConfig.setKeyPassword("123456");
    sslConfig.setKeystorePassword("123456");
    sslConfig.setTrustFile(getClass().getClassLoader().getResource("clientStore.jks").getPath());
    sslConfig.setTrustPassword("123456");
    sslConfig.setClientMode(true);               // Client mode
    
    // Add the SSL Handler to the head of the pipeline
    pipeline.addFirst(new SSLHandler(sslConfig));
    
    // Other handlers
    pipeline.addLast(new StringEncoder());
    pipeline.addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER));
    pipeline.addLast(new StringDecoder());
    pipeline.addLast(new MyBusinessHandler());
});
client.start(connectHandler);
```

## SSL Handshake Listeners

You can register a handshake listener to be notified when the SSL handshake completes:

```java
channel.setSslHandshakeListener(new IHandshakeListener() {
    @Override
    public void handshakeComplete() {
        System.out.println("SSL handshake completed");
    }

    @Override
    public void handshakeFailed(Exception e) {
        System.err.println("SSL handshake failed: " + e.getMessage());
    }
});
```

## Generating Test Certificates

Use the JDK's built-in `keytool` to generate self-signed certificates:

```bash
# Generate the server keystore
keytool -genkey -alias server -keyalg RSA -keysize 2048 -validity 365 \
  -keystore serverStore.jks -storepass 123456 -keypass 123456 \
  -dname "CN=localhost, OU=Getty, O=Getty, L=City, ST=State, C=CN"

# Generate the client keystore
keytool -genkey -alias client -keyalg RSA -keysize 2048 -validity 365 \
  -keystore clientStore.jks -storepass 123456 -keypass 123456 \
  -dname "CN=localhost, OU=Getty, O=Getty, L=City, ST=State, C=CN"

# Export the server certificate
keytool -export -alias server -file server.cer -keystore serverStore.jks -storepass 123456

# Import the server certificate into the client truststore
keytool -import -alias server -file server.cer -keystore clientStore.jks -storepass 123456 -noprompt

# Export the client certificate
keytool -export -alias client -file client.cer -keystore clientStore.jks -storepass 123456

# Import the client certificate into the server truststore
keytool -import -alias client -file client.cer -keystore serverStore.jks -storepass 123456 -noprompt
```

## Caveats

1. **The SSL Handler must be added to the head of the pipeline**: use `pipeline.addFirst()` instead of `addLast()`
2. **clientMode must be set correctly**: `false` on the server, `true` on the client
3. **Mutual authentication**: when `clientAuthRequired(true)` is set, clients must provide a certificate
4. **Performance impact**: SSL encryption/decryption consumes CPU; use appropriate key lengths in production
5. **Certificate paths**: use `getClass().getClassLoader().getResource().getPath()` to get resource paths under the classpath

## Next Steps

- [Advanced Features: ChannelGroup & Flow Control](Advanced-Features-ChannelGroup-and-Flow-Control) — broadcasting and flow control
- [Heartbeat & Reconnection](Heartbeat-and-Reconnection) — connection keep-alive mechanisms
- [AIO Programming Guide](AIO-Programming-Guide) — details of the AIO model
