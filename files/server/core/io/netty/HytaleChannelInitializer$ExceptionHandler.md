# server/core/io/netty/HytaleChannelInitializer$ExceptionHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/netty/HytaleChannelInitializer$ExceptionHandler.java`

## Types

### class `ExceptionHandler`

```java
class ExceptionHandler extends ChannelInboundHandlerAdapter /* */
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

