# server/core/io/transport/Transport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/transport/Transport.java`
- **Package:** `com.hypixel.hytale.server.core.io.transport`

## Imports

- `io.netty.channel.ChannelFuture`
- `java.net.InetSocketAddress`

## Types

### interface `Transport`

```java
public interface Transport
```

#### Fields

- `throws InterruptedException`

#### Methods / Constructors

- **method** `ChannelFuture bind(InetSocketAddress paramInetSocketAddress)`
- **method** `TransportType getType()`
- **method** `void shutdown()`

