# server/core/io/handlers/IPacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/handlers/IPacketHandler.java`
- **Package:** `com.hypixel.hytale.server.core.io.handlers`

## Imports

- `com.hypixel.hytale.protocol.Packet`
- `com.hypixel.hytale.server.core.universe.PlayerRef`
- `java.util.function.Consumer`
- `javax.annotation.Nonnull`

## Types

### interface `IPacketHandler`

```java
public interface IPacketHandler
```

#### Methods / Constructors

- **method** `String getIdentifier()`
- **method** `PlayerRef getPlayerRef()`
- **method** `void registerHandler(int paramInt, @Nonnull Consumer<Packet> paramConsumer)`
- **method** `void registerNoOpHandlers(int... paramVarArgs)`

