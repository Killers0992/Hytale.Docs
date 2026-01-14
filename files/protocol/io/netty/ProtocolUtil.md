# protocol/io/netty/ProtocolUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/io/netty/ProtocolUtil.java`

## Types

### class `ProtocolUtil`

```java
final class ProtocolUtil
```

#### Fields

- `int APPLICATION_AUTH_FAILED`  
  _final_
- `int APPLICATION_INVALID_VERSION`  
  _final_
- `int APPLICATION_NO_ERROR`  
  _final_
- `int APPLICATION_RATE_LIMITED`  
  _final_
- `ChannelFutureListener CLOSE_ON_COMPLETE`  
  _final_
- `int errorCode`
- `Channel parent`
- `Channel parent`
- `QuicChannel quicChannel`
- `QuicChannel quicChannel`
- `QuicChannel quicChannel`
- `QuicChannel quicChannel`

#### Methods / Constructors

- **ctor** `close(false, errorCode, Unpooled.EMPTY_BUFFER)`
- **ctor** `close(false, errorCode, Unpooled.EMPTY_BUFFER)`
- **ctor** `close()`
- **ctor** `close(true, errorCode, Unpooled.EMPTY_BUFFER)`
- **ctor** `close(true, errorCode, Unpooled.EMPTY_BUFFER)`
- **ctor** `close()`
- **method** `void closeApplicationConnection(@Nonnull Channel channel)`  
  _static_
- **ctor** `closeApplicationConnection(channel, 0)`
- **method** `void closeApplicationConnection(@Nonnull Channel channel, int errorCode)`  
  _static_
- **method** `void closeApplicationOnComplete(ChannelFuture future)`  
  _static_
- **method** `void closeConnection(@Nonnull Channel channel)`  
  _static_
- **ctor** `closeConnection(channel, QuicTransportError.PROTOCOL_VIOLATION)`
- **method** `void closeConnection(@Nonnull Channel channel, @Nonnull QuicTransportError error)`  
  _static_
- **ctor** `code()`
- **ctor** `if(channel instanceof QuicChannel)`
- **ctor** `if(parent instanceof QuicChannel)`
- **ctor** `if(channel instanceof QuicChannel)`
- **ctor** `if(parent instanceof QuicChannel)`
- **ctor** `parent()`
- **ctor** `parent()`

