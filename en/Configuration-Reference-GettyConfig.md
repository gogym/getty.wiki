# Configuration Reference: GettyConfig

`GettyConfig` is Getty's unified configuration class, shared by both clients and servers. This page lists all configurable options and their descriptions.

[中文](../配置参考：GettyConfig) | **English**

## Basic Configuration

| Option | Type | Default | Description |
|--------|------|--------|------|
| `host` | String | null | Server address. On the server side, null binds to all network interfaces |
| `port` | int | 0 | Listen/connect port |
| `client` | boolean | false | Whether in client mode (set automatically by the Starter) |

## Buffer Configuration

| Option | Type | Default | Description |
|--------|------|--------|------|
| `readBufferSize` | int | 4096 (4KB) | Read buffer size in bytes |
| `bufferWriterQueueSize` | int | 1048576 (1MB) | Write queue capacity in bytes |
| `direct` | boolean | false | Whether to use direct memory (DirectByteBuffer) |

## Flow Control Configuration

| Option | Type | Default | Description |
|--------|------|--------|------|
| `flowControl` | boolean | false | Flow control switch |
| `highWaterMark` | int | = bufferWriterQueueSize | High watermark: when pending write data reaches this value, the channel is marked unwritable |
| `lowWaterMark` | int | = highWaterMark / 2 | Low watermark: when pending write data drops to this value, the channel becomes writable again |

## Socket Options

Standard socket options are set via the `setOption` method:

```java
GettyConfig config = new GettyConfig();
config.setOption(StandardSocketOptions.SO_KEEPALIVE, true);
config.setOption(StandardSocketOptions.TCP_NODELAY, true);
config.setOption(StandardSocketOptions.SO_RCVBUF, 64 * 1024);
config.setOption(StandardSocketOptions.SO_SNDBUF, 64 * 1024);
config.setOption(StandardSocketOptions.SO_REUSEADDR, true);
```

Commonly supported options:

| Option | Description |
|------|------|
| `SO_SNDBUF` | Send buffer size |
| `SO_RCVBUF` | Receive buffer size |
| `SO_KEEPALIVE` | Keep the connection alive (TCP-level heartbeat) |
| `SO_REUSEADDR` | Reuse address (common on servers) |
| `TCP_NODELAY` | Disable Nagle's algorithm (reduce latency) |

## Usage Examples

### Simple Construction

```java
// Server - port only
AioServerStarter server = new AioServerStarter(8888);

// Server - address and port
AioServerStarter server = new AioServerStarter("0.0.0.0", 8888);

// Client - address and port
AioClientStarter client = new AioClientStarter("127.0.0.1", 8888);
```

### Custom Configuration

```java
GettyConfig config = new GettyConfig();
config.setHost("127.0.0.1");
config.setPort(8888);

// Enlarge the read buffer
config.setReadBufferSize(8 * 1024);

// Use direct memory
config.setDirect(true);

// Enable flow control
config.setFlowControl(true);
config.setHighWaterMark(512 * 1024);   // 512KB
config.setLowWaterMark(256 * 1024);    // 256KB

// Socket options
config.setOption(StandardSocketOptions.TCP_NODELAY, true);
config.setOption(StandardSocketOptions.SO_KEEPALIVE, true);

// Create the Starter with the config
AioServerStarter server = new AioServerStarter(config);
```

### Client Configuration

```java
GettyConfig config = new GettyConfig();
config.setHost("192.168.1.100");
config.setPort(9999);
config.setReadBufferSize(16 * 1024);

AioClientStarter client = new AioClientStarter(config);
client.channelInitializer(channel -> {
    // Configure the pipeline...
});
client.start(new ConnectHandler() {
    @Override
    public void onCompleted(AbstractSocketChannel channel) {
        System.out.println("Connected");
    }
    @Override
    public void onFailed(Throwable exc) {
        System.err.println("Connection failed: " + exc.getMessage());
    }
});
```

## Starter-specific Configuration

### AIO Server

```java
AioServerStarter server = new AioServerStarter(8888);
server.writeThreadNum(4);    // Write thread count (default 4, enough for tens of thousands of connections)
server.bossThreadNum(4);     // Boss thread count (at least 3)
```

### NIO Server

```java
NioServerStarter server = new NioServerStarter(8888);
server.socketMode(SocketMode.TCP);  // TCP or UDP
server.bossThreadNum(4);            // Boss thread count
```

### NIO Client

```java
NioClientStarter client = new NioClientStarter("127.0.0.1", 8888);
client.socketMode(SocketMode.TCP);  // TCP or UDP
```

## Next Steps

- [AIO Programming Guide](AIO-Programming-Guide) — detailed usage of the AIO model
- [NIO Programming Guide](NIO-Programming-Guide) — detailed usage of the NIO model
- [SSL/TLS Encrypted Communication](SSL-TLS-Encrypted-Communication) — SSL configuration
