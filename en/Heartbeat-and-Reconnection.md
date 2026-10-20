# Heartbeat & Reconnection

This page introduces Getty's heartbeat keep-alive and reconnection mechanisms.

[中文](../心跳与断线重连) | **English**

## Heartbeat Keep-Alive

### Overview

Getty's heartbeat mechanism is a collaboration of three components:

1. **IdleStateHandler** — idle state detection, based on O(1) timing-wheel scheduling
2. **HeartBeatTimeOutHandler** — heartbeat timeout handling (user-defined)
3. **ReConnectHandler** — reconnection after disconnection (used on clients)

```
Connection established → IdleStateHandler starts timing
    ↓ read/write idle timeout
IdleState event fired
    ↓
HeartBeatTimeOutHandler receives the event and sends a heartbeat
    ↓ peer unresponsive / connection dropped
ReConnectHandler triggers reconnection
```

### IdleStateHandler

The idle-state detection handler, which monitors a channel's read/write idle status.

```java
// Reader idle times out after 60 seconds, writer idle not checked
pipeline.addLast(new IdleStateHandler(60, 0));

// Reader idle 30 seconds, writer idle 10 seconds
pipeline.addLast(new IdleStateHandler(30, 10));

// With a custom time unit
pipeline.addLast(new IdleStateHandler(5, 0, TimeUnit.MINUTES));

// Multiple channels sharing one timing wheel (recommended, saves resources)
HashedWheelTimer sharedTimer = new HashedWheelTimer(100, TimeUnit.MILLISECONDS);
pipeline.addLast(new IdleStateHandler(sharedTimer, 60, 0, TimeUnit.SECONDS));
```

**Constructor parameters:**

| Parameter | Description |
|------|------|
| `readerIdleTime` | Reader idle timeout, 0 means not checked |
| `writerIdleTime` | Writer idle timeout, 0 means not checked |
| `unit` | Time unit |
| `timer` | Shared timing wheel (optional, recommended for multi-channel scenarios) |

### Handling Heartbeat Timeouts

Override `userEventTriggered` in your business handler to process idle events:

```java
public class HeartBeatHandler extends SimpleChannelInboundHandler<String> {
    
    private int idleCount = 0;
    
    @Override
    public void userEventTriggered(ChannelHandlerContext ctx, IdleState evt) throws Exception {
        if (evt == IdleState.READER_IDLE) {
            idleCount++;
            System.out.println("Reader idle, count " + idleCount);
            
            if (idleCount >= 3) {
                // 3 consecutive reader idles, close the connection
                System.out.println("3 consecutive reader idles, closing connection");
                ctx.channel().close();
            }
        } else if (evt == IdleState.WRITER_IDLE) {
            // Writer idle, send a heartbeat
            System.out.println("Writer idle, sending heartbeat");
            ctx.channel().writeAndFlush("PING\r\n");
        }
    }
    
    @Override
    public void channelRead0(AbstractSocketChannel ch, String msg) {
        idleCount = 0;  // Message received, reset the idle counter
        
        if ("PING".equals(msg)) {
            // Heartbeat received, reply with PONG
            ch.writeAndFlush("PONG\r\n");
        } else {
            // Normal business message
            System.out.println("Received: " + msg);
        }
    }
}
```

### Complete Heartbeat Pipeline Configuration

```java
server.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    
    // 1. Idle detection (reader idle 60 seconds)
    pipeline.addLast(new IdleStateHandler(60, 0));
    
    // 2. Codecs
    pipeline.addLast(new StringEncoder());
    pipeline.addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER));
    pipeline.addLast(new StringDecoder());
    
    // 3. Business handler (contains heartbeat logic)
    pipeline.addLast(new HeartBeatHandler());
});
```

## Reconnection

### ReConnectHandler

Client reconnection handler, supporting both AIO and NIO modes.

```java
// Basic usage: reconnect with linearly increasing delay
pipeline.addLast(new ReConnectHandler(
    client,          // AioClientStarter or NioClientStarter
    1,               // Initial delay (seconds)
    10,              // Maximum delay (seconds)
    1                // Delay increment (seconds)
));
```

**Constructor parameters:**

| Parameter | Description |
|------|------|
| `client` | The client Starter instance |
| `initialDelay` | Delay before the first reconnection attempt |
| `maxDelay` | Maximum reconnection delay |
| `increment` | Delay increment after each reconnection attempt |

**Reconnection strategy:**
- 1st retry: delay 1 second
- 2nd retry: delay 2 seconds (1 + 1)
- 3rd retry: delay 3 seconds (2 + 1)
- ...until maxDelay (10 seconds) is reached, then stays constant

### Complete Client Heartbeat + Reconnection Configuration

```java
AioClientStarter client = new AioClientStarter("127.0.0.1", 8888);
client.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    
    // 1. Idle detection (writer idle 30 seconds → send heartbeat)
    pipeline.addLast(new IdleStateHandler(0, 30));
    
    // 2. Codecs
    pipeline.addLast(new StringEncoder());
    pipeline.addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER));
    pipeline.addLast(new StringDecoder());
    
    // 3. Business handler
    pipeline.addLast(new SimpleChannelInboundHandler<String>() {
        @Override
        public void channelRead0(AbstractSocketChannel ch, String msg) {
            if ("PONG".equals(msg)) {
                System.out.println("Heartbeat response received");
            } else {
                System.out.println("Received: " + msg);
            }
        }
        
        @Override
        public void userEventTriggered(ChannelHandlerContext ctx, IdleState evt) {
            if (evt == IdleState.WRITER_IDLE) {
                // Writer idle, send heartbeat
                ctx.channel().writeAndFlush("PING\r\n");
            }
        }
    });
    
    // 4. Reconnection (added last)
    pipeline.addLast(new ReConnectHandler(client, 1, 10, 1));
});

client.start(new ConnectHandler() {
    @Override
    public void onCompleted(AbstractSocketChannel channel) {
        System.out.println("Connected");
        channel.writeAndFlush("Hello\r\n");
    }

    @Override
    public void onFailed(Throwable exc) {
        System.err.println("Connection failed: " + exc.getMessage());
    }
});
```

## Timing Wheel Design

`IdleStateHandler` uses a `HashedWheelTimer` instead of a traditional `ScheduledExecutorService`:

- Scheduling and cancellation are both O(1)
- Multiple IdleStateHandler instances can share one Timer
- A single thread can serve tens of thousands of connections
- Timed tasks are cancelled automatically when a channel closes — no resource leaks

```java
// Create a shared timing wheel
HashedWheelTimer sharedTimer = new HashedWheelTimer(100, TimeUnit.MILLISECONDS);

// All channels share the same Timer
server.channelInitializer(channel -> {
    channel.getChannelPipeline()
        .addLast(new IdleStateHandler(sharedTimer, 60, 0, TimeUnit.SECONDS))
        .addLast(/* other handlers */);
});
```

## Next Steps

- [Advanced Features: ChannelGroup & Flow Control](Advanced-Features-ChannelGroup-and-Flow-Control) — broadcasting and flow control
- [SSL/TLS Encrypted Communication](SSL-TLS-Encrypted-Communication) — encrypted transport
- [AIO Programming Guide](AIO-Programming-Guide) — details of the AIO model
