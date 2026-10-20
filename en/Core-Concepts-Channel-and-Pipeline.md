# Core Concepts: Channel & Pipeline

This page details the two most central concepts in Getty: Channel and Pipeline (chain of responsibility).

[中文](../核心概念：Channel与Pipeline) | **English**

## Channel

### Channel Types

Getty provides three channel implementations, all extending `AbstractSocketChannel`:

| Channel Class | I/O Model | Protocol | Description |
|--------|---------|------|------|
| `AioChannel` | AIO (NIO2) | TCP | Based on `AsynchronousSocketChannel`, driven by OS async callbacks |
| `NioChannel` | NIO | TCP | Based on `SocketChannel` + `Selector`, EventLoop-driven |
| `UdpChannel` | NIO | UDP | Based on `DatagramChannel` + `Selector` |

### Core Channel API

```java
// Write data out (encoded through the pipeline)
channel.writeAndFlush(Object msg);

// Two-step write: encode and append to the buffer first, then flush out
channel.write(Object msg);
channel.flush();

// Close the channel
channel.close();

// Get the channel's unique identifier
String id = channel.getChannelId();

// Whether the channel is closed
boolean closed = channel.isInvalid();

// Long-lived / short-lived connection mode
channel.setKeepAlive(true);  // default true
```

### Channel Attributes

Every channel carries a thread-safe attribute map you can bind arbitrary business data to:

```java
// Set attributes
channel.setChannelAttribute("userId", "user-001");
channel.setChannelAttribute("session", sessionObj);

// Get an attribute
String userId = (String) channel.getChannelAttribute("userId");

// Remove an attribute
channel.removeChannelAttribute("userId");

// Get all attributes (ConcurrentSafeMap)
ConcurrentSafeMap<String, Object> attrs = channel.getChannelAttribute();
```

### Channel Close Listeners

You can register listeners to be notified when a channel closes:

```java
// Add a close listener
channel.addChannelFutureListener(ch -> {
    System.out.println("Channel closed: " + ch.getChannelId());
    // Perform cleanup logic
});

// Set a close listener (replaces all existing listeners)
channel.setChannelFutureListener(ch -> {
    // ...
});

// Remove a listener
channel.removeChannelFutureListener(listener);
```

## Pipeline (Chain of Responsibility)

### Basic Concept

The Pipeline is Getty's core design. It uses a doubly-linked list structure to chain multiple handlers together to process inbound and outbound events.

```
Inbound direction (head → tail):
  head → [Decoder] → [SSLHandler] → [BusinessHandler] → tail

Outbound direction (tail → head):
  tail → [BusinessHandler] → [SSLHandler] → [Encoder] → head → writeToSocket
```

### Adding Handlers

Configure the Pipeline when a channel is established, via `ChannelInitializer`:

```java
server.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    
    // Add encoder (outbound)
    pipeline.addLast(new StringEncoder());
    
    // Add frame splitter (inbound)
    pipeline.addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER));
    
    // Add decoder (inbound)
    pipeline.addLast(new StringDecoder());
    
    // Add business handler (inbound)
    pipeline.addLast(new MyBusinessHandler());
});
```

### addFirst vs addLast

- `addLast(handler)` — append to the tail of the list (most common)
- `addFirst(handler)` — prepend to the head of the list (typically for low-level handlers such as SSL)

```java
// SSL is usually added at the very front
pipeline.addFirst(new SSLHandler(sslConfig));

// Codecs and business handlers are appended in order
pipeline.addLast(new StringEncoder());
pipeline.addLast(new StringDecoder());
pipeline.addLast(new MyHandler());
```

### Event Propagation

- **Inbound events** (read, connection established, connection closed, exception, heartbeat) propagate from head to tail
- **Outbound events** (write) propagate from tail to head
- After handling, each handler calls `ctx.fireChannelProcess()` to pass the event to the next one

```java
public class MyHandler extends ChannelInboundHandlerAdapter {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object in) throws Exception {
        // Process the data
        System.out.println("Received: " + in);
        // Pass to the next inbound handler
        super.channelRead(ctx, in);
    }
}
```

## Handler

### Handler Base Classes

| Base Class | Description | When to Use |
|------|------|---------|
| `ChannelHandlerAdapter` | General base class, all events pass through by default | Handle both inbound and outbound |
| `ChannelInboundHandlerAdapter` | Inbound handler base class | Only care about inbound events |
| `ChannelAllBoundHandlerAdapter` | Bidirectional handler base class | Semantically a "bidirectional handler" |
| `SimpleChannelInboundHandler<T>` | Generic message handler | **Recommended for the business layer**, automatic type conversion |

### SimpleChannelInboundHandler

The most commonly used business handler base class, which automatically converts messages to the specified type:

```java
public class MyHandler extends SimpleChannelInboundHandler<String> {
    
    // Connection established
    @Override
    public void channelAdded(ChannelHandlerContext ctx) {
        System.out.println("Connection established");
    }
    
    // Message received (automatically converted to String)
    @Override
    public void channelRead0(AbstractSocketChannel channel, String msg) {
        System.out.println("Received: " + msg);
        channel.writeAndFlush("echo: " + msg + "\r\n");
    }
    
    // Connection closed
    @Override
    public void channelClosed(ChannelHandlerContext ctx) {
        System.out.println("Connection closed");
    }
    
    // Exception handling
    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        System.err.println("Exception: " + cause.getMessage());
        ctx.channel().close();
    }
    
    // Heartbeat idle event
    @Override
    public void userEventTriggered(ChannelHandlerContext ctx, IdleState evt) {
        if (evt == IdleState.READER_IDLE) {
            System.out.println("Reader idle, sending heartbeat");
        }
    }
}
```

### ChannelHandlerContext

Every handler added to a Pipeline is bound to a `ChannelHandlerContext`, which lets you:

```java
// Get the current channel
AbstractSocketChannel ch = ctx.channel();

// Pass the event to the next handler
ctx.fireChannelProcess(channelState, data);
```

## Writing Custom Handlers

### Inbound Handler Example

```java
public class MessageCounter extends ChannelInboundHandlerAdapter {
    
    private int count = 0;
    
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object in) {
        count++;
        System.out.println("Received " + count + " messages");
        // Continue passing to the next handler
        ctx.fireChannelProcess(ChannelState.CHANNEL_READ, in);
    }
}
```

### Outbound Encoder Example

```java
public class JsonEncoder extends ChannelHandlerAdapter {
    
    @Override
    public void channelWrite(ChannelHandlerContext ctx, Object obj) throws Exception {
        if (obj instanceof MyMessage) {
            String json = toJson((MyMessage) obj);
            byte[] bytes = json.getBytes(StandardCharsets.UTF_8);
            // Acquire a pooled buffer
            PooledByteBuffer buf = ctx.channel().getByteBufferPool().acquire(bytes.length);
            buf.writeBytes(bytes);
            // Pass to the next outbound handler
            ctx.fireChannelProcess(ChannelState.CHANNEL_WRITE, buf);
        } else {
            ctx.fireChannelProcess(ChannelState.CHANNEL_WRITE, obj);
        }
    }
}
```

## Next Steps

- [Configuration Reference: GettyConfig](Configuration-Reference-GettyConfig) — all configurable options
- [AIO Programming Guide](AIO-Programming-Guide) — detailed usage of the AIO model
- [NIO Programming Guide](NIO-Programming-Guide) — detailed usage of the NIO model
