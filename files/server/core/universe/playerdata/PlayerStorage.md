# server/core/universe/playerdata/PlayerStorage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/playerdata/PlayerStorage.java`
- **Package:** `com.hypixel.hytale.server.core.universe.playerdata`

## Imports

- `com.hypixel.hytale.component.Holder`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `java.io.IOException`
- `java.util.concurrent.CompletableFuture`
- `java.util.Set`
- `java.util.UUID`
- `javax.annotation.Nonnull`

## Types

### interface `PlayerStorage`

```java
public interface PlayerStorage
```

#### Fields

- `throws IOException`

#### Methods / Constructors

- **method** `Set<UUID> getPlayers()`
- **method** `CompletableFuture<Holder<EntityStore>> load(@Nonnull UUID paramUUID)`
- **method** `CompletableFuture<Void> remove(@Nonnull UUID paramUUID)`
- **method** `CompletableFuture<Void> save(@Nonnull UUID paramUUID, @Nonnull Holder<EntityStore> paramHolder)`

