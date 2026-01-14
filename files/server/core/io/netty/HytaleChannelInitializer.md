# server/core/io/netty/HytaleChannelInitializer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/netty/HytaleChannelInitializer.java`

## Types

### class `HytaleChannelInitializer`

```java
public class HytaleChannelInitializer extends ChannelInitializer<Channel> /* */
```

#### Fields

- `X509Certificate clientCert`
- `AtomicBoolean handled`  
  _final_
- `ChannelHandler handler`
- `String identifier`
- `Duration initialTimeout`
- `String msg`
- `QuicChannel parentChannel`
- `InitialPacketHandler playerConnection`
- `QuicStreamChannel quicStreamChannel`
- `HytaleServerConfig.RateLimitConfig rateLimitConfig`
- `boolean readTimeout`
- `PacketStatsRecorderImpl statsRecorder`
- `boolean writeTimeout`

#### Methods / Constructors

- **method** `new AtomicBoolean()`
- **method** `void channelInactive(@Nonnull ChannelHandlerContext ctx)`  
  _public_
- **ctor** `channelInactive(ctx)`
- **method** `void exceptionCaught(@Nonnull ChannelHandlerContext ctx, Throwable cause)`  
  _public_
- **method** `void exceptionCaught(@Nonnull ChannelHandlerContext ctx, Throwable cause)`  
  _public_
- **ctor** `get()`
- **ctor** `get("handler")`
- **ctor** `getIdentifier()`
- **ctor** `getInitialTimeout()`
- **ctor** `getRateLimitConfig()`
- **ctor** `if(channel instanceof QuicStreamChannel)`
- **ctor** `if(clientCert != null)`
- **ctor** `if(cause instanceof java.nio.channels.ClosedChannelException)`
- **ctor** `if(handler instanceof PlayerChannelHandler)`
- **ctor** `if(cause instanceof io.netty.handler.timeout.TimeoutException)`
- **method** `void initChannel(Channel channel)`  
  _protected_
- **method** `new InitialPacketHandler(channel)`
- **ctor** `log("Got exception from netty pipeline in HytaleChannelInitializer!")`
- **ctor** `log("Already handled exception in ExceptionHandler but got another!")`
- **ctor** `log(msg, identifier)`
- **ctor** `log(msg, identifier)`
- **method** `new PacketStatsRecorderImpl()`
- **ctor** `parent()`
- **ctor** `registered(null)`
- **ctor** `set(clientCert)`
- **ctor** `set(statsRecorder)`

### class `ExceptionHandler`

```java
static class ExceptionHandler extends ChannelInboundHandlerAdapter
```

#### Fields

- `AtomicBoolean handled`  
  _final_
- `ChannelHandler handler`
- `String identifier`
- `String msg`
- `boolean readTimeout`
- `boolean writeTimeout`

#### Methods / Constructors

- **method** `new AtomicBoolean()`
- **method** `void exceptionCaught(@Nonnull ChannelHandlerContext ctx, Throwable cause)`  
  _public_
- **ctor** `get("handler")`
- **ctor** `getIdentifier()`
- **ctor** `if(cause instanceof java.nio.channels.ClosedChannelException)`
- **ctor** `if(handler instanceof PlayerChannelHandler)`
- **ctor** `if(cause instanceof io.netty.handler.timeout.TimeoutException)`
- **ctor** `log("Already handled exception in ExceptionHandler but got another!")`
- **ctor** `log(msg, identifier)`
- **ctor** `log(msg, identifier)`

