# Advanced Features: ChannelGroup & Flow Control

This page introduces Getty's ChannelGroup (channel broadcast) and flow control (backpressure) mechanisms.

[中文](../高级特性：ChannelGroup与流控) | **English**

## ChannelGroup

### Overview

`DefaultChannelGroup` manages a set of channels and supports broadcasting messages to all of them. Internally it uses a `ConcurrentHashMap`, so read operations are lock-free.

**Features:**
- Adding a channel automatically registers a close listener; closed channels are removed from the group automatically
- Optimal broadcast traversal performance (volatile read)
- Weakly consistent iterators that never throw `ConcurrentModificationException`

### Basic Usage

```java
// Create a channel group
DefaultChannelGroup group = new DefaultChannelGroup("all-clients");

// Use it in a server handler
public class ServerHandler extends SimpleChannelInboundHandler<String> {
    
    @Override
    public void channelAdded(ChannelHandlerContext ctx) {
        // New connections join the group
        group.add(ctx.channel());
        System.out.println("Currently online: " + group.size());
    }
    
    @Override
    public void channelRead0(AbstractSocketChannel ch, String msg) {
        // Broadcast the message to all clients
        group.writeToAll("broadcast: " + msg + "\r\n");
    }
}
```

### API Reference

| Method | Description |
|------|------|
| `add(channel)` | Add a channel to the group |
| `remove(channel)` | Remove a channel from the group |
| `find(id)` | Find a channel by ID |
| `writeToAll(msg)` | Broadcast a message to all channels |
| `size()` | Number of channels in the group |
| `isEmpty()` | Whether the group is empty |
| `clear()` | Remove all channels from the group |
| `contains(channel)` | Whether a channel is in the group |
| `iterator()` | Get the channel iterator |

### Multiple Groups

You can create multiple groups to categorize connections:

```java
// Group by business type
DefaultChannelGroup vipGroup = new DefaultChannelGroup("vip");
DefaultChannelGroup normalGroup = new DefaultChannelGroup("normal");

@Override
public void channelRead0(AbstractSocketChannel ch, String msg) {
    // Choose the broadcast target by business logic
    if (isVip(ch)) {
        vipGroup.writeToAll(msg + "\r\n");
    } else {
        normalGroup.writeToAll(msg + "\r\n");
    }
}
```

## Flow Control (Backpressure)

### Overview

Getty supports write-side flow control based on high/low watermarks, preventing the write buffer from growing without bound and causing OOM.

**How it works:**
- When pending data in the write queue reaches the **high watermark**, the channel is marked **unwritable**
- When pending data drops to the **low watermark**, the channel becomes **writable** again

### Configuring Flow Control

```java
GettyConfig config = new GettyConfig();
config.setFlowControl(true);                    // Enable flow control
config.setBufferWriterQueueSize(1024 * 1024);   // Write queue capacity 1MB
config.setHighWaterMark(800 * 1024);            // High watermark 800KB
config.setLowWaterMark(200 * 1024);             // Low watermark 200KB
```

### Flow Control Parameters

| Parameter | Default | Description |
|------|--------|------|
| `flowControl` | false | Flow control switch |
| `bufferWriterQueueSize` | 1MB | Total write queue capacity |
| `highWaterMark` | = bufferWriterQueueSize | High watermark: marked unwritable at this value |
| `lowWaterMark` | = highWaterMark / 2 | Low watermark: writable again once it drops to this value |

### Checking Writable State

```java
// Check whether the channel is writable in a business handler
@Override
public void channelRead0(AbstractSocketChannel ch, String msg) {
    if (ch.isWriteable()) {
        // Channel writable, send normally
        ch.writeAndFlush("response\r\n");
    } else {
        // Channel unwritable (write buffer full), drop or buffer as you wish
        System.out.println("Channel unwritable, write buffer is full");
    }
}
```

### writeAndFlush Return Value

```java
// writeAndFlush returns false when rejected by flow control
boolean success = ch.writeAndFlush(msg);
if (!success) {
    // Message rejected, write buffer is full
    System.out.println("Write rejected by flow control");
}
```

### Flow Control Recommendations

1. **Set watermarks sensibly**: the high watermark should not exceed 80% of the write queue capacity
2. **Strategy when unwritable**: drop messages, buffer to disk, or close slow connections
3. **Monitor the write queue**: prolonged unwritable state may indicate insufficient downstream consumption
4. **Off by default**: flow control is disabled by default and most scenarios don't need it

## Channel Attribute Binding

Besides ChannelGroup, channel attributes enable per-connection state management:

```java
// Bind user info
@Override
public void channelAdded(ChannelHandlerContext ctx) {
    ctx.channel().setChannelAttribute("userId", "user-001");
    ctx.channel().setChannelAttribute("loginTime", System.currentTimeMillis());
}

// Read attributes
@Override
public void channelRead0(AbstractSocketChannel ch, String msg) {
    String userId = (String) ch.getChannelAttribute("userId");
    System.out.println("User " + userId + " sent: " + msg);
}
```

## Next Steps

- [Heartbeat & Reconnection](Heartbeat-and-Reconnection) — connection keep-alive mechanisms
- [SSL/TLS Encrypted Communication](SSL-TLS-Encrypted-Communication) — encrypted transport
- [Configuration Reference: GettyConfig](Configuration-Reference-GettyConfig) — full configuration reference
