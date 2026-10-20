# Getty Documentation (English)

[中文](../Home) | **English**

Welcome to Getty — a high-performance networking framework based entirely on Java NIO/AIO implementations.

## Introduction

Getty supports both AIO (NIO2) and NIO I/O models. Its design draws on Netty, providing a chain-of-responsibility pipeline, a three-level memory pool, zero-copy and more, while staying lightweight and easy to read.

### Modules

| Module | Description |
|------|------|
| **getty-core** | Core engine: channel management, three-level memory pool, event loop, chain-of-responsibility pipeline, SSL, utilities |
| **getty-expansion** | Pluggable extensions: HTTP / WebSocket / MQTT / Protobuf / string codecs, heartbeat, reconnection, IP filtering, traffic statistics |
| **getty-example** | Usage examples: string, HTTP, WebSocket, MQTT, Protobuf and more scenarios |

## Documentation Index

- [Quick Start](Quick-Start)
- [Architecture Overview](Architecture-Overview)
- [Core Concepts: Channel & Pipeline](Core-Concepts-Channel-and-Pipeline)
- [Configuration Reference: GettyConfig](Configuration-Reference-GettyConfig)
- [AIO Programming Guide](AIO-Programming-Guide)
- [NIO Programming Guide](NIO-Programming-Guide)
- [UDP Communication Guide](UDP-Communication-Guide)
- [Protocol Codecs: String & HTTP](Protocol-Codecs-String-and-HTTP)
- [Protocol Codecs: WebSocket, MQTT & Protobuf](Protocol-Codecs-WebSocket-MQTT-and-Protobuf)
- [SSL/TLS Encrypted Communication](SSL-TLS-Encrypted-Communication)
- [Advanced Features: ChannelGroup & Flow Control](Advanced-Features-ChannelGroup-and-Flow-Control)
- [Heartbeat & Reconnection](Heartbeat-and-Reconnection)

## Requirements

- **JDK**: Java 8 or later
- **Build tool**: Maven 3.x
- **No third-party runtime dependencies** (slf4j is an optional logging facade)

## Maven Dependency

```xml
<!-- Core engine (required) -->
<dependency>
    <groupId>com.gettyio</groupId>
    <artifactId>getty-core</artifactId>
    <version>3.0.0</version>
</dependency>

<!-- Protocol codec extensions (optional) -->
<dependency>
    <groupId>com.gettyio</groupId>
    <artifactId>getty-expansion</artifactId>
    <version>3.0.0</version>
</dependency>
```

## Minimal Example

```java
// Start an echo server in 3 lines
AioServerStarter server = new AioServerStarter(8888);
server.channelInitializer(ch -> {
    ch.getChannelPipeline()
      .addLast(new StringEncoder())
      .addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER))
      .addLast(new StringDecoder())
      .addLast(new SimpleChannelInboundHandler<String>() {
          @Override
          public void channelRead0(AbstractSocketChannel ch, String msg) {
              ch.writeAndFlush("echo: " + msg + "\r\n");
          }
      });
});
server.start();
```

## License

Apache License 2.0
