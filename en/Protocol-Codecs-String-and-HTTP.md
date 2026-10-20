# Protocol Codecs: String & HTTP

This page introduces how to use the string protocol and HTTP protocol codecs in Getty.

[中文](../协议编解码：字符串与HTTP) | **English**

## String Protocol

### DelimiterFrameDecoder

Splits sticky/half packets by a given delimiter and passes complete messages to the downstream decoder.

```java
// Frame by "\r\n" (most common)
pipeline.addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER));

// Frame by a custom delimiter
pipeline.addLast(new DelimiterFrameDecoder("\n".getBytes()));
```

### FixedLengthFrameDecoder

Splits messages by fixed length.

```java
// Each message is exactly 100 bytes
pipeline.addLast(new FixedLengthFrameDecoder(100));
```

### String Codecs

```java
// Outbound: String → byte[]
pipeline.addLast(new StringEncoder());

// Inbound: byte[] → String
pipeline.addLast(new StringDecoder());
```

### Complete String Communication Pipeline

```java
pipeline.addLast(new StringEncoder());                                          // Outbound encode
pipeline.addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER)); // Inbound framing
pipeline.addLast(new StringDecoder());                                          // Inbound decode
pipeline.addLast(new MyBusinessHandler());                                      // Business logic
```

**Note:** when sending messages you must append the delimiter manually:

```java
channel.writeAndFlush("Hello\r\n");  // "\r\n" at the end
```

## HTTP Protocol

### Handlers

| Handler | Direction | Description |
|--------|------|------|
| `HttpRequestDecoder` | Inbound | HTTP request decoder (used on the server side) |
| `HttpResponseEncoder` | Outbound | HTTP response encoder (used on the server side) |
| `HttpClientCodec` | Bidirectional | HTTP client codec (used on the client side) |

### HTTP Server

```java
AioServerStarter server = new AioServerStarter(8888);
server.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    
    // HTTP codecs
    pipeline.addLast(new HttpResponseEncoder());
    pipeline.addLast(new HttpRequestDecoder());
    
    // Business handler
    pipeline.addLast(new SimpleChannelInboundHandler<HttpMessage>() {
        @Override
        public void channelRead0(AbstractSocketChannel ch, HttpMessage msg) {
            // Get the request method
            String method = msg.getMethod();     // GET, POST, etc.
            String uri = msg.getUri();           // /api/users
            String version = msg.getHttpVersion(); // HTTP/1.1
            
            // Get the request headers
            HttpHeaders headers = msg.getHeaders();
            String contentType = headers.get("Content-Type");
            
            // Get the request body
            HttpBody body = msg.getBody();
            String bodyStr = body.getString(StandardCharsets.UTF_8);
            
            // Build the response
            HttpMessage response = new HttpMessage();
            response.setHttpVersion("HTTP/1.1");
            response.setStatus(200);
            response.setStatusDescription("OK");
            response.getHeaders().set("Content-Type", "text/plain; charset=UTF-8");
            response.setBody(new HttpBody("Hello, HTTP!".getBytes(StandardCharsets.UTF_8)));
            
            // Send the response
            ch.writeAndFlush(response);
        }
    });
});
server.start();
```

### HTTP Client

```java
AioClientStarter client = new AioClientStarter("127.0.0.1", 8888);
client.channelInitializer(channel -> {
    ChannelPipeline pipeline = channel.getChannelPipeline();
    pipeline.addLast(new HttpResponseEncoder());
    pipeline.addLast(new HttpRequestDecoder());
    pipeline.addLast(new SimpleChannelInboundHandler<HttpMessage>() {
        @Override
        public void channelRead0(AbstractSocketChannel ch, HttpMessage msg) {
            System.out.println("Response status: " + msg.getStatus());
            System.out.println("Response body: " + msg.getBody().getString(StandardCharsets.UTF_8));
        }
    });
});

client.start(new ConnectHandler() {
    @Override
    public void onCompleted(AbstractSocketChannel channel) {
        // Build a GET request
        HttpMessage request = new HttpMessage();
        request.setMethod("GET");
        request.setUri("/api/hello");
        request.setHttpVersion("HTTP/1.1");
        request.getHeaders().set("Host", "127.0.0.1:8888");
        channel.writeAndFlush(request);
    }

    @Override
    public void onFailed(Throwable exc) {
        System.err.println("Connection failed: " + exc.getMessage());
    }
});
```

### HttpMessage Object Structure

```
HttpMessage
├── method             Request method (GET/POST/PUT/DELETE...)
├── uri                Request URI
├── httpVersion        HTTP version (HTTP/1.1)
├── status             Response status code (200/404/500...)
├── statusDescription  Status description (OK/Not Found...)
├── headers            HttpHeaders (request/response headers)
│   ├── get(name)           Get header value
│   ├── set(name, value)    Set header value
│   └── contains(name)      Whether a header exists
└── body               HttpBody (request/response body)
    ├── getBytes()          Get byte array
    └── getString(charset)  Get string
```

### Supported Test Paths

See the `getty-example/http` module, which supports the following scenarios:

| Path | Description |
|------|------|
| `GET /` | Basic GET request |
| `GET /params?id=1&name=test` | URL query parameters |
| `POST /form` | application/x-www-form-urlencoded form |
| `POST /upload` | multipart/form-data file upload |
| `GET /headers` | Custom header echo |
| `GET /keep-alive` | Keep-Alive connection test |
| `GET /json` | JSON response |

## Next Steps

- [Protocol Codecs: WebSocket, MQTT & Protobuf](Protocol-Codecs-WebSocket-MQTT-and-Protobuf) — other protocols
- [SSL/TLS Encrypted Communication](SSL-TLS-Encrypted-Communication) — HTTPS setup
- [Heartbeat & Reconnection](Heartbeat-and-Reconnection) — connection keep-alive
