# server/core/io/transport/TCPTransport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/transport/TCPTransport.java`

## Types

### class `TCPTransport`

```java
public class TCPTransport implements Transport
```

#### Fields

- `ServerBootstrap bootstrap`  
  _final_
- `EventLoopGroup bossGroup`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `ServerChannel> serverChannel`
- `EventLoopGroup workerGroup`  
  _final_

#### Methods / Constructors

- **ctor** `await(1L, TimeUnit.SECONDS)`
- **ctor** `await(1L, TimeUnit.SECONDS)`
- **method** `ChannelFuture bind(InetSocketAddress address)`  
  _public_
- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(InterruptedException e)`
- **ctor** `forEnclosingClass()`
- **ctor** `getEventLoopGroup(1, "ServerBossGroup")`
- **ctor** `getEventLoopGroup("ServerWorkerGroup")`
- **ctor** `getServerChannel()`
- **method** `TransportType getType()`  
  _public_
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `log("Shutting down bossGroup...")`
- **ctor** `log("Failed to await for listener to close!")`
- **ctor** `log("Shutting down workerGroup...")`
- **ctor** `log("Failed to await for listener to close!")`
- **method** `void shutdown()`  
  _public_
- **ctor** `sync()`
- **ctor** `sync()`
- **method** `public TCPTransport()`
- **ctor** `validate()`

