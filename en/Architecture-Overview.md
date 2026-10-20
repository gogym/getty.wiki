# Architecture Overview

This page introduces Getty's overall architecture to help you understand the responsibilities of each layer and how they collaborate.

[中文](../架构概览) | **English**

## Layered Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                      User Business Code                      │
│  Extend SimpleChannelInboundHandler for business logic       │
├──────────────────────────────────────────────────────────────┤
│              Pipeline (Chain of Responsibility)              │
│   SSLHandler → Decoder → BusinessHandler → Encoder           │
│   Inbound:  head → tail (next direction)                     │
│   Outbound: tail → head (prev direction) → writeToSocket     │
├──────────────────────────────────────────────────────────────┤
│                       Channel Layer                          │
│   AioChannel / NioChannel / UdpChannel                       │
│   Unified API: writeAndFlush / close / starRead              │
├──────────────────────────────────────────────────────────────┤
│                       I/O Model Layer                        │
│   AIO: AsynchronousSocketChannel + CompletionHandler         │
│        + shared write thread group (AioWriteThreadGroup)     │
│   NIO: SocketChannel + Selector + NioEventLoop               │
│   UDP: DatagramChannel + Selector                            │
├──────────────────────────────────────────────────────────────┤
│                      Memory Pool Layer                       │
│   Three-level pool: PoolThreadCache → PoolArena → PoolChunk  │
│   Zero-copy: slice / asByteBuffer / readArray                │
│   Reference counting: retain / release auto-return           │
└──────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Starter

The Starter is Getty's entry class. It creates I/O channels, initializes the memory pool, and boots up the threading model.

| Class | Purpose |
|------|------|
| `AioServerStarter` | AIO server starter |
| `AioClientStarter` | AIO client starter |
| `NioServerStarter` | NIO server starter (also supports UDP) |
| `NioClientStarter` | NIO client starter (also supports UDP) |

All Starters support fluent chained configuration:

```java
AioServerStarter server = new AioServerStarter(config)
    .channelInitializer(initializer)
    .writeThreadNum(4)
    .bossThreadNum(4);
server.start();
```

### 2. Channel

`AbstractSocketChannel` is the abstract base class of all channels, hiding the underlying differences between AIO/NIO/UDP:

- `AioChannel` — AIO asynchronous channel
- `NioChannel` — NIO TCP channel
- `UdpChannel` — NIO UDP channel

Unified API:

| Method | Description |
|------|------|
| `writeAndFlush(obj)` | Encode through the pipeline then write data out |
| `write(obj)` | Encode through the pipeline then append to the write buffer, without triggering an actual write |
| `flush()` | Flush the write buffer, triggering an actual write |
| `close()` | Safely close the channel, triggering listeners |
| `starRead()` | Start reading data |
| `getChannelPipeline()` | Get the chain-of-responsibility pipeline |
| `getChannelAttribute()` | Channel attribute binding |
| `isInvalid()` | Whether the channel is closed |

### 3. Pipeline (Chain of Responsibility)

The Pipeline uses a doubly-linked list structure with inbound and outbound directions:

```
Inbound (read):   head → Decoder → SSLHandler → BusinessHandler → tail
Outbound (write): tail → BusinessHandler → SSLHandler → Encoder → head → writeToSocket
```

- **Inbound events** (connection established, data read, connection closed, exception, heartbeat) propagate from head to tail along the list
- **Outbound events** (data write) propagate from tail to head

### 4. Handler

All handlers implement the `ChannelBoundHandler` interface and typically extend one of these base classes:

| Base class | Purpose |
|------|------|
| `ChannelHandlerAdapter` | General base class, all events pass through by default |
| `ChannelInboundHandlerAdapter` | Inbound handler base class |
| `ChannelAllBoundHandlerAdapter` | Bidirectional (inbound + outbound) handler base class |
| `SimpleChannelInboundHandler<T>` | Generic message handler (recommended for the business layer) |

Event callback methods:

| Method | Triggered When |
|------|---------|
| `channelAdded(ctx)` | Channel established, handler added to the pipeline |
| `channelClosed(ctx)` | Channel closed |
| `channelRead(ctx, in)` | Data received |
| `channelWrite(ctx, obj)` | Data written out (outbound direction) |
| `exceptionCaught(ctx, cause)` | An exception occurs |
| `userEventTriggered(ctx, evt)` | User event (e.g. heartbeat idle timeout) |

### 5. Memory Pool

Getty implements a three-level memory pool, drawing on Netty's `PooledByteBufAllocator` design:

```
PoolThreadCache (L1 thread-local cache)
    ↓ miss
PoolArena (L2 arena manager)
    ↓ miss
PoolChunk (L3 binary-tree memory chunk, 16MB by default)
```

- Same-thread allocation ~0ns, no lock contention
- Cross-thread release goes through a lock-free MPSC queue, ~5ns CAS latency
- Binary-tree O(log N) allocate/free, low fragmentation
- Reference counting `retain/release`, buffers automatically returned to the pool when the count reaches zero

### 6. I/O Threading Model

#### AIO Model

```
┌──────────────────────────────────────┐
│  AsynchronousChannelGroup (Boss pool)│
│  Handles accept events               │
├──────────────────────────────────────┤
│  CompletionHandler                   │
│  Reads driven by OS callbacks        │
├──────────────────────────────────────┤
│  AioWriteThreadGroup (shared writers)│
│  4 write threads handle all channels │
│  park when idle, zero CPU spinning   │
└──────────────────────────────────────┘
```

#### NIO Model

```
┌──────────────────────────────────────┐
│  Accept Thread (non-daemon)          │
│  Handles accept events               │
├──────────────────────────────────────┤
│  NioEventLoop pool (worker threads)  │
│  Each EventLoop manages a channel set│
│  Polls Selectors for read/write      │
│  Read buffers reused per EventLoop   │
└──────────────────────────────────────┘
```

## Data Flow

### Read Flow (Inbound)

1. The underlying channel reads data into a `PooledByteBuffer`
2. `invokePipeline(CHANNEL_READ, readBuf)` propagates forward starting from head
3. A Decoder decodes the data (e.g. `StringDecoder` turns bytes into a String)
4. It arrives at the BusinessHandler's `channelRead0` method
5. The read buffer is released

### Write Flow (Outbound)

1. The user calls `channel.writeAndFlush(obj)`
2. `reverseInvokePipeline(CHANNEL_WRITE, obj)` propagates backward starting from tail
3. An Encoder encodes the data (e.g. `StringEncoder` turns a String into a `PooledByteBuffer`)
4. It reaches the head node, which calls `writeToSocket` to write to the underlying channel
5. In AIO the shared write thread group writes out asynchronously; in NIO the EventLoop writes out when OP_WRITE is ready

## Next Steps

- [Core Concepts: Channel & Pipeline](Core-Concepts-Channel-and-Pipeline) — a deep dive into channels and pipelines
- [Configuration Reference: GettyConfig](Configuration-Reference-GettyConfig) — all configurable options
- [AIO Programming Guide](AIO-Programming-Guide) / [NIO Programming Guide](NIO-Programming-Guide) — concrete programming models
