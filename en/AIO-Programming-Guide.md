# AIO Programming Guide

This page details how to program with Getty's AIO (asynchronous I/O) model.

[中文](../AIO编程指南) | **English**

## AIO Model Overview

AIO (Asynchronous I/O) is built on Java NIO2's `AsynchronousSocketChannel`: the OS kernel completes I/O operations and then notifies the application via callbacks.

**Characteristics:**
- Reads are driven by OS callbacks to `CompletionHandler`
- Writes are managed by the shared write thread group `AioWriteThreadGroup`
- Ideal for high-concurrency long-lived connection scenarios (10K+ connections)
- When there is no data, write threads `park` and block — zero CPU spinning

## Server

### Basic Usage

```java
AioServerStarter server = new AioServerStarter(8888);
server.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    pipeline.addLast(new StringEncoder());
    pipeline.addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER));
    pipeline.addLast(new StringDecoder());
    pipeline.addLast(new MyHandler());
});
server.start();
```

### Custom Thread Parameters

```java
AioServerStarter server = new AioServerStarter(8888);
server.writeThreadNum(8);    // Write thread count (default 4)
server.bossThreadNum(4);     // Boss thread count (at least 3)
server.channelInitializer(channel -> {
    // ...
});
server.start();
```

### Using GettyConfig

```java
GettyConfig config = new GettyConfig();
config.setHost("0.0.0.0");
config.setPort(8888);
config.setReadBufferSize(8 * 1024);
config.setDirect(true);  // Use direct memory

AioServerStarter server = new AioServerStarter(config);
server.channelInitializer(channel -> {
    // ...
});
server.start();
```

## Client

### Basic Usage

```java
AioClientStarter client = new AioClientStarter("127.0.0.1", 8888);
client.channelInitializer(channel -> {
    channel.getChannelPipeline()
        .addLast(new StringEncoder())
        .addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER))
        .addLast(new StringDecoder())
        .addLast(new MyHandler());
});

// Synchronous start (blocks until connected)
client.start();

// Asynchronous start (recommended, with connection callbacks)
client.start(new ConnectHandler() {
    @Override
    public void onCompleted(AbstractSocketChannel channel) {
        // Connection established, ready to send data
        channel.writeAndFlush("Hello\r\n");
    }

    @Override
    public void onFailed(Throwable exc) {
        System.err.println("Connection failed: " + exc.getMessage());
    }
});
```

### Using GettyConfig

```java
GettyConfig config = new GettyConfig();
config.setHost("127.0.0.1");
config.setPort(8888);

AioClientStarter client = new AioClientStarter(config);
client.channelInitializer(channel -> {
    // ...
});
client.start(connectHandler);
```

## Threading Model

```
┌─────────────────────────────────────────────┐
│  AsynchronousChannelGroup                   │
│  ┌─────────────────────────────────────┐    │
│  │ Boss thread pool (3 threads default)│    │
│  │ Handles accepting new connections   │    │
│  └─────────────────────────────────────┘    │
├─────────────────────────────────────────────┤
│  ReadCompletionHandler                      │
│  Each channel's reads complete via OS       │
│  callbacks                                  │
├─────────────────────────────────────────────┤
│  AioWriteThreadGroup                        │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐│
│  │Write-1 │ │Write-2 │ │Write-3 │ │Write-4 ││
│  └────────┘ └────────┘ └────────┘ └────────┘│
│  4 write threads share all channels' output │
│  channel.write() submits async, OS writes   │
│  in parallel                                │
└─────────────────────────────────────────────┘
```

## Connection Management

### Channel Attributes

```java
// Bind business attributes in a handler
@Override
public void channelAdded(ChannelHandlerContext ctx) {
    AbstractSocketChannel ch = ctx.channel();
    ch.setChannelAttribute("loginTime", System.currentTimeMillis());
}
```

### Channel Group (Broadcasting)

```java
// Create a channel group
DefaultChannelGroup group = new DefaultChannelGroup("all-channels");

// New connections join the group
@Override
public void channelAdded(ChannelHandlerContext ctx) {
    group.add(ctx.channel());
}

// Broadcast a message
group.writeToAll("broadcast message\r\n");
```

### Short-Lived Connection Mode

```java
// Set short-lived mode: auto-close after writing
channel.setKeepAlive(false);
channel.writeAndFlush("response\r\n");
// The channel closes automatically once the write completes
```

## Complete Example

See `AioServer` and `AioClient` in the `getty-example/string` module:

```java
// Complete server example
public class AioServer {
    public static void main(String[] args) throws Exception {
        AioServerStarter server = new AioServerStarter(8888);
        server.channelInitializer(channel -> {
            ChannelPipeline pipeline = channel.getChannelPipeline();
            pipeline.addLast(new StringEncoder());
            pipeline.addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER));
            pipeline.addLast(new StringDecoder());
            pipeline.addLast(new SimpleHandler());
        });
        server.start();
        System.out.println("AIO server started, port: 8888");
    }
}
```

## Next Steps

- [NIO Programming Guide](NIO-Programming-Guide) — comparison with the NIO model
- [SSL/TLS Encrypted Communication](SSL-TLS-Encrypted-Communication) — SSL setup for AIO
- [Heartbeat & Reconnection](Heartbeat-and-Reconnection) — connection keep-alive mechanisms
