# NIO Programming Guide

This page details how to program with Getty's NIO (non-blocking I/O) model.

[中文](../NIO编程指南) | **English**

## NIO Model Overview

NIO is built on Java NIO's `SocketChannel` + `Selector`, driven by EventLoop event polling.

**Characteristics:**
- Read/write events are driven by `Selector` polling in `NioEventLoop`
- Read buffers are reused at the EventLoop level, reducing memory allocation
- `SelectedSelector` automatically detects and recovers from the Selector empty-poll bug
- selectedKeys uses the `toArray + clear` pattern to avoid iterator allocation
- Ideal for medium-concurrency scenarios that need fine-grained control

## Server

### Basic Usage

```java
NioServerStarter server = new NioServerStarter(8888);
server.socketMode(SocketMode.TCP)
      .channelInitializer(channel -> {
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
NioServerStarter server = new NioServerStarter(8888);
server.bossThreadNum(4);  // Boss thread count (at least 3)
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

NioServerStarter server = new NioServerStarter(config);
server.socketMode(SocketMode.TCP);
server.channelInitializer(channel -> {
    // ...
});
server.start();
```

## Client

### Basic Usage

```java
NioClientStarter client = new NioClientStarter("127.0.0.1", 8888);
client.socketMode(SocketMode.TCP)
      .channelInitializer(channel -> {
          channel.getChannelPipeline()
              .addLast(new StringEncoder())
              .addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER))
              .addLast(new StringDecoder())
              .addLast(new MyHandler());
      });

// Synchronous start
client.start();

// Asynchronous start (recommended)
client.start(new ConnectHandler() {
    @Override
    public void onCompleted(AbstractSocketChannel channel) {
        channel.writeAndFlush("Hello\r\n");
    }

    @Override
    public void onFailed(Throwable exc) {
        System.err.println("Connection failed: " + exc.getMessage());
    }
});
```

## Threading Model

```
┌─────────────────────────────────────────────┐
│  Accept Thread (non-daemon)                 │
│  Handles accepting new connections          │
│  Keeps the JVM alive until shutdown         │
├─────────────────────────────────────────────┤
│  NioEventLoop pool (worker threads)         │
│  ┌─────────────────────────────────────┐    │
│  │ EventLoop-1: Selector + channels 1  │    │
│  │ EventLoop-2: Selector + channels 2  │    │
│  │ EventLoop-3: Selector + channels 3  │    │
│  │ ...                                 │    │
│  └─────────────────────────────────────┘    │
│  New connections distributed round-robin    │
│  Each EventLoop handles read/write alone    │
└─────────────────────────────────────────────┘
```

## NIO vs AIO

| Feature | AIO Model | NIO Model |
|------|---------|---------|
| Underlying channel | `AsynchronousSocketChannel` | `SocketChannel` + `Selector` |
| Read driver | OS callback `CompletionHandler` | `EventLoop` select polling |
| Write driver | Shared write thread group `AioWriteThreadGroup` | `EventLoop` OP_WRITE |
| Best for | High-concurrency long-lived connections (10K+) | Medium concurrency, fine-grained control |
| Starter | `AioServerStarter` / `AioClientStarter` | `NioServerStarter` / `NioClientStarter` |

**Switching models:** just replace the Starter class name — the pipeline configuration and business handler code stay exactly the same.

## Complete Example

See `NioServer` and `NioClient` in the `getty-example/string` module:

```java
// NIO TCP server
public class NioServer {
    public static void main(String[] args) {
        try {
            NioServerStarter server = new NioServerStarter(8888);
            server.socketMode(SocketMode.TCP).channelInitializer(channel -> {
                ChannelPipeline pipeline = channel.getChannelPipeline();
                pipeline.addLast(new StringEncoder());
                pipeline.addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER));
                pipeline.addLast(new StringDecoder());
                pipeline.addLast(new SimpleHandler());
            }).start();
            System.out.println("NIO TCP server started, port: 8888");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

## Next Steps

- [AIO Programming Guide](AIO-Programming-Guide) — comparison with the AIO model
- [UDP Communication Guide](UDP-Communication-Guide) — using UDP mode
- [SSL/TLS Encrypted Communication](SSL-TLS-Encrypted-Communication) — SSL setup for NIO
