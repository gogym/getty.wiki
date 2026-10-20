# Quick Start

This page shows how to quickly set up a Getty server and client to exchange basic messages.

[中文](../快速开始) | **English**

## 1. Add Dependencies

### Maven

```xml
<!-- Core engine (required) -->
<dependency>
    <groupId>com.gettyio</groupId>
    <artifactId>getty-core</artifactId>
    <version>3.0.0</version>
</dependency>

<!-- Protocol codec extensions (optional, provides string/HTTP/WebSocket codecs) -->
<dependency>
    <groupId>com.gettyio</groupId>
    <artifactId>getty-expansion</artifactId>
    <version>3.0.0</version>
</dependency>
```

### Gradle

```groovy
implementation 'com.gettyio:getty-core:3.0.0'
implementation 'com.gettyio:getty-expansion:3.0.0'
```

## 2. Start an AIO Server

```java
import com.gettyio.core.channel.starter.AioServerStarter;
import com.gettyio.core.channel.AbstractSocketChannel;
import com.gettyio.core.pipeline.in.SimpleChannelInboundHandler;
import com.gettyio.expansion.handler.codec.string.*;

public class MyServer {
    public static void main(String[] args) throws Exception {
        // Create an AIO server listening on port 8888
        AioServerStarter server = new AioServerStarter(8888);
        
        // Configure the pipeline
        server.channelInitializer(channel -> {
            channel.getChannelPipeline()
                // Outbound: string encoder
                .addLast(new StringEncoder())
                // Inbound: frame by "\r\n"
                .addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER))
                // Inbound: string decoder
                .addLast(new StringDecoder())
                // Business handler
                .addLast(new SimpleChannelInboundHandler<String>() {
                    @Override
                    public void channelRead0(AbstractSocketChannel ch, String msg) {
                        System.out.println("Received message: " + msg);
                        // Echo reply
                        ch.writeAndFlush("echo: " + msg + "\r\n");
                    }

                    @Override
                    public void channelAdded(com.gettyio.core.pipeline.ChannelHandlerContext ctx) {
                        System.out.println("New connection established");
                    }

                    @Override
                    public void channelClosed(com.gettyio.core.pipeline.ChannelHandlerContext ctx) {
                        System.out.println("Connection closed");
                    }
                });
        });
        
        // Start
        server.start();
        System.out.println("AIO server started, port: 8888");
    }
}
```

## 3. Start an AIO Client

```java
import com.gettyio.core.channel.starter.AioClientStarter;
import com.gettyio.core.channel.starter.ConnectHandler;
import com.gettyio.core.channel.AbstractSocketChannel;
import com.gettyio.core.pipeline.in.SimpleChannelInboundHandler;
import com.gettyio.expansion.handler.codec.string.*;

public class MyClient {
    public static void main(String[] args) throws Exception {
        AioClientStarter client = new AioClientStarter("127.0.0.1", 8888);
        
        client.channelInitializer(channel -> {
            channel.getChannelPipeline()
                .addLast(new StringEncoder())
                .addLast(new DelimiterFrameDecoder(DelimiterFrameDecoder.LINE_DELIMITER))
                .addLast(new StringDecoder())
                .addLast(new SimpleChannelInboundHandler<String>() {
                    @Override
                    public void channelRead0(AbstractSocketChannel ch, String msg) {
                        System.out.println("Received reply from server: " + msg);
                    }
                });
        });
        
        // Connect asynchronously, send a message once connected
        client.start(new ConnectHandler() {
            @Override
            public void onCompleted(AbstractSocketChannel channel) {
                // Connection established
                channel.writeAndFlush("Hello, Getty!\r\n");
            }

            @Override
            public void onFailed(Throwable exc) {
                System.err.println("Connection failed: " + exc.getMessage());
            }
        });
    }
}
```

## 4. Using the NIO Model

Just replace the Starter with its NIO counterpart — everything else stays exactly the same:

```java
// Server
NioServerStarter server = new NioServerStarter(8888);
server.socketMode(SocketMode.TCP)
      .channelInitializer(channel -> { /* same as above */ });
server.start();

// Client
NioClientStarter client = new NioClientStarter("127.0.0.1", 8888);
client.socketMode(SocketMode.TCP)
      .channelInitializer(channel -> { /* same as above */ });
client.start(connectHandler);
```

## 5. Run and Test

1. Start the server `MyServer` first
2. Then start the client `MyClient`
3. Console output:
   ```
   # Server
   New connection established
   Received message: Hello, Getty!
   
   # Client
   Received reply from server: echo: Hello, Getty!
   ```

## Next Steps

- Learn the overall design in the [Architecture Overview](Architecture-Overview)
- See the detailed [AIO Programming Guide](AIO-Programming-Guide) and [NIO Programming Guide](NIO-Programming-Guide)
- Refer to the complete example code in the `getty-example` module
