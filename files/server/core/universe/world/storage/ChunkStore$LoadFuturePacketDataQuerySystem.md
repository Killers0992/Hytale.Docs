# server/core/universe/world/storage/ChunkStore$LoadFuturePacketDataQuerySystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/ChunkStore$LoadFuturePacketDataQuerySystem.java`
- **Package:** `com.hypixel.hytale.server.core.universe.world.storage`

## Imports

- `com.hypixel.hytale.component.system.data.EntityDataSystem`
- `com.hypixel.hytale.protocol.Packet`
- `com.hypixel.hytale.server.core.universe.PlayerRef`
- `java.util.concurrent.CompletableFuture`

## Types

### class `LoadFuturePacketDataQuerySystem`

```java
abstract class LoadFuturePacketDataQuerySystem extends EntityDataSystem<ChunkStore, PlayerRef, CompletableFuture<Packet>>
```

