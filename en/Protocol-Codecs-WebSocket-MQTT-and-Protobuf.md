# Protocol Codecs: WebSocket, MQTT & Protobuf

This page introduces how to use the WebSocket, MQTT and Protobuf protocols in Getty.

[中文](../协议编解码：WebSocket与MQTT与Protobuf) | **English**

## WebSocket

### Handlers

| Handler | Direction | Description |
|--------|------|------|
| `WebSocketEncoder` | Outbound | WebSocket frame encoding |
| `WebSocketDecoder` | Inbound | WebSocket frame decoding |
| `WebSocketHandShake` | — | WebSocket handshake handling |

### WebSocket Server

```java
AioServerStarter server = new AioServerStarter(8888);
server.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    
    pipeline.addLast(new WebSocketEncoder());
    pipeline.addLast(new WebSocketDecoder());
    pipeline.addLast(new SimpleChannelInboundHandler<WebSocketRequest>() {
        @Override
        public void channelRead0(AbstractSocketChannel ch, WebSocketRequest msg) {
            // Received a WebSocket text message
            System.out.println("Received: " + msg.getContent());
            // Reply
            ch.writeAndFlush("echo: " + msg.getContent());
        }
    });
});
server.start();
```

### WebSocket Client

```java
AioClientStarter client = new AioClientStarter("127.0.0.1", 8888);
client.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    pipeline.addLast(new WebSocketEncoder());
    pipeline.addLast(new WebSocketDecoder());
    pipeline.addLast(new SimpleChannelInboundHandler<WebSocketRequest>() {
        @Override
        public void channelRead0(AbstractSocketChannel ch, WebSocketRequest msg) {
            System.out.println("Received: " + msg.getContent());
        }
    });
});
client.start(connectHandler);
```

### Supported Frame Types

- Text Frame
- Binary Frame
- Ping/Pong Frames
- Close Frame

## MQTT

### Handlers

| Handler | Direction | Description |
|--------|------|------|
| `MqttEncoder` | Outbound | MQTT message encoding (singleton `MqttEncoder.INSTANCE`) |
| `MqttDecoder` | Inbound | MQTT 3.1.1 message decoding |

### MQTT Server

```java
AioServerStarter server = new AioServerStarter(9999);
server.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    
    // MQTT codecs
    pipeline.addLast(MqttEncoder.INSTANCE);
    pipeline.addLast(new MqttDecoder());
    
    // Business handler
    pipeline.addLast(new SimpleChannelInboundHandler<MqttMessage>() {
        @Override
        public void channelRead0(AbstractSocketChannel ch, MqttMessage msg) {
            MqttFixedHeader fixedHeader = msg.getFixedHeader();
            System.out.println("Message type: " + fixedHeader.getMessageType());
            
            // Handle by message type
            switch (fixedHeader.getMessageType()) {
                case CONNECT:
                    // Handle the connect request
                    MqttConnAckMessage connAck = MqttMessageBuilders.connAck()
                        .returnCode(MqttConnectReturnCode.CONNECTION_ACCEPTED)
                        .build();
                    ch.writeAndFlush(connAck);
                    break;
                case PUBLISH:
                    // Handle the published message
                    System.out.println("Topic: " + msg.getVariableHeader());
                    break;
                case PINGREQ:
                    // Respond to the heartbeat
                    ch.writeAndFlush(MqttMessageBuilders.pingResp().build());
                    break;
                case DISCONNECT:
                    ch.close();
                    break;
            }
        }
    });
});
server.start();
```

### MQTT Client

```java
AioClientStarter client = new AioClientStarter("127.0.0.1", 9999);
client.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    pipeline.addLast(MqttEncoder.INSTANCE);
    pipeline.addLast(new MqttDecoder());
    pipeline.addLast(new SimpleChannelInboundHandler<MqttMessage>() {
        @Override
        public void channelRead0(AbstractSocketChannel ch, MqttMessage msg) {
            System.out.println("Received MQTT message: " + msg.getFixedHeader().getMessageType());
        }
    });
});

client.start(new ConnectHandler() {
    @Override
    public void onCompleted(AbstractSocketChannel channel) {
        // Send the CONNECT message
        MqttConnectMessage connect = MqttMessageBuilders.connect()
            .clientId("client-001")
            .protocolVersion(MqttVersion.MQTT_3_1_1)
            .cleanSession(true)
            .keepAlive(60)
            .build();
        channel.writeAndFlush(connect);
    }

    @Override
    public void onFailed(Throwable exc) {
        System.err.println("Connection failed: " + exc.getMessage());
    }
});
```

### Supported MQTT Message Types

| Message Type | Description |
|---------|------|
| CONNECT | Client connection request |
| CONNACK | Server connection acknowledgment |
| PUBLISH | Published message |
| PUBACK | Publish acknowledgment (QoS 1) |
| PUBREC / PUBREL / PUBCOMP | QoS 2 flow |
| SUBSCRIBE | Subscribe request |
| SUBACK | Subscribe acknowledgment |
| UNSUBSCRIBE | Unsubscribe request |
| UNSUBACK | Unsubscribe acknowledgment |
| PINGREQ / PINGRESP | Heartbeat request/response |
| DISCONNECT | Disconnect |

## Protobuf

### Handlers

| Handler | Direction | Description |
|--------|------|------|
| `ProtobufEncoder` | Outbound | Protobuf message encoding |
| `ProtobufDecoder` | Inbound | Protobuf message decoding |
| `ProtobufVarint32FrameDecoder` | Inbound | Varint32 length-frame splitting |
| `ProtobufVarint32LengthFieldPrepender` | Outbound | Varint32 length prefix prepending |

### Protobuf Server

```java
AioServerStarter server = new AioServerStarter(9999);
server.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    
    // Outbound: length prefix + Protobuf encoding
    pipeline.addLast(new ProtobufVarint32LengthFieldPrepender());
    pipeline.addLast(new ProtobufEncoder());
    
    // Inbound: length-frame splitting + Protobuf decoding
    pipeline.addLast(new ProtobufVarint32FrameDecoder());
    pipeline.addLast(new ProtobufDecoder(
        MessageClass.Message.getDefaultInstance()  // Pass in the default message instance
    ));
    
    // Business handler
    pipeline.addLast(new SimpleChannelInboundHandler<MessageClass.Message>() {
        @Override
        public void channelRead0(AbstractSocketChannel ch, MessageClass.Message msg) {
            System.out.println("Received Protobuf message: " + msg.getId());
            // Handle business logic...
        }
    });
});
server.start();
```

### Protobuf Client

```java
AioClientStarter client = new AioClientStarter("127.0.0.1", 9999);
client.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    
    pipeline.addLast(new ProtobufVarint32LengthFieldPrepender());
    pipeline.addLast(new ProtobufEncoder());
    pipeline.addLast(new ProtobufVarint32FrameDecoder());
    pipeline.addLast(new ProtobufDecoder(
        MessageClass.Message.getDefaultInstance()
    ));
    pipeline.addLast(new SimpleChannelInboundHandler<MessageClass.Message>() {
        @Override
        public void channelRead0(AbstractSocketChannel ch, MessageClass.Message msg) {
            System.out.println("Received reply: " + msg.getId());
        }
    });
});

client.start(new ConnectHandler() {
    @Override
    public void onCompleted(AbstractSocketChannel channel) {
        // Build and send a Protobuf message
        MessageClass.Message msg = MessageClass.Message.newBuilder()
            .setId(1)
            .setReqType(1)
            .setMsgTime(System.currentTimeMillis())
            .setSenderId("user-001")
            .setSenderName("Alice")
            .build();
        channel.writeAndFlush(msg);
    }

    @Override
    public void onFailed(Throwable exc) {
        System.err.println("Connection failed: " + exc.getMessage());
    }
});
```

### Protobuf Pipeline Ordering

```
Outbound direction (addLast order):
  1. ProtobufVarint32LengthFieldPrepender  — Prepend Varint32 length prefix
  2. ProtobufEncoder                        — Serialize to bytes

Inbound direction (addLast order):
  1. ProtobufVarint32FrameDecoder           — Split by Varint32 length frames
  2. ProtobufDecoder                        — Deserialize into Message objects
  3. BusinessHandler                        — Business logic
```

## Next Steps

- [SSL/TLS Encrypted Communication](SSL-TLS-Encrypted-Communication) — encrypted transport
- [Heartbeat & Reconnection](Heartbeat-and-Reconnection) — connection keep-alive
- [Advanced Features: ChannelGroup & Flow Control](Advanced-Features-ChannelGroup-and-Flow-Control) — broadcasting and flow control
