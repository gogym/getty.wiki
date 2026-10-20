# UDP Communication Guide

This page explains how to do UDP communication with Getty.

[中文](../UDP通信指南) | **English**

## UDP Overview

Getty's UDP support is built on NIO's `DatagramChannel` and is used almost exactly like TCP — just set `socketMode` to `UDP`.

**Characteristics:**
- Connectionless, no accept phase needed
- Data is sent and received as `DatagramPacket`s
- Broadcasting and multicasting supported
- Use `NioServerStarter` / `NioClientStarter` with `SocketMode.UDP`

## Server

```java
NioServerStarter server = new NioServerStarter(9999);
server.socketMode(SocketMode.UDP);
server.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    // UDP uses dedicated DatagramPacket codecs
    pipeline.addLast(new DatagramPacketEncoder());
    pipeline.addLast(new DatagramPacketDecoder());
    // Business handler
    pipeline.addLast(new SimpleChannelInboundHandler<DatagramPacket>() {
        @Override
        public void channelRead0(AbstractSocketChannel channel, DatagramPacket packet) {
            // Read the data
            String msg = new String(packet.getData(), 0, packet.getLength(), StandardCharsets.UTF_8);
            System.out.println("Received UDP data: " + msg);
            
            // Reply (target address must be specified)
            byte[] response = ("Echo: " + msg).getBytes(StandardCharsets.UTF_8);
            DatagramPacket reply = new DatagramPacket(
                response, response.length,
                packet.getSocketAddress()
            );
            channel.writeAndFlush(reply);
        }
    });
});
server.start();
```

## Client

```java
NioClientStarter client = new NioClientStarter("127.0.0.1", 9999);
client.socketMode(SocketMode.UDP);
client.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    pipeline.addLast(new DatagramPacketEncoder());
    pipeline.addLast(new DatagramPacketDecoder());
    pipeline.addLast(new SimpleChannelInboundHandler<DatagramPacket>() {
        @Override
        public void channelRead0(AbstractSocketChannel channel, DatagramPacket packet) {
            String msg = new String(packet.getData(), 0, packet.getLength(), StandardCharsets.UTF_8);
            System.out.println("Received reply: " + msg);
        }
    });
});

client.start(new ConnectHandler() {
    @Override
    public void onCompleted(AbstractSocketChannel channel) {
        // Send a UDP datagram
        byte[] data = "Hello UDP".getBytes(StandardCharsets.UTF_8);
        DatagramPacket packet = new DatagramPacket(
            data, data.length,
            new InetSocketAddress("127.0.0.1", 9999)
        );
        channel.writeAndFlush(packet);
    }

    @Override
    public void onFailed(Throwable exc) {
        System.err.println("Startup failed: " + exc.getMessage());
    }
});
```

## DatagramPacket Codecs

| Handler | Direction | Description |
|--------|------|------|
| `DatagramPacketEncoder` | Outbound | Encodes a `DatagramPacket` into bytes and writes it out |
| `DatagramPacketDecoder` | Inbound | Wraps received bytes into a `DatagramPacket` |

## Caveats

1. **UDP is connectionless**: after the client's `start()`, the `onCompleted` callback means the channel is ready and data can be sent immediately
2. **Datagram size**: the safe UDP limit is about 60KB; keep individual messages under 512 bytes for network compatibility
3. **No delivery guarantee**: UDP does not guarantee message delivery; packet loss must be handled by the application
4. **Target address**: an `InetSocketAddress` target must be specified when sending

## Complete Example

See `UdpServer` and `UdpClient` in the `getty-example/string` module.

## Next Steps

- [Protocol Codecs: String & HTTP](Protocol-Codecs-String-and-HTTP) — TCP string protocol
- [AIO Programming Guide](AIO-Programming-Guide) — TCP AIO model
- [NIO Programming Guide](NIO-Programming-Guide) — TCP NIO model
