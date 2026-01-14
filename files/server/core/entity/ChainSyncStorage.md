# server/core/entity/ChainSyncStorage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/ChainSyncStorage.java`
- **Package:** `com.hypixel.hytale.server.core.entity`

## Imports

- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.protocol.InteractionState`
- `com.hypixel.hytale.protocol.InteractionSyncData`
- `com.hypixel.hytale.protocol.packets.interaction.SyncInteractionChain`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `javax.annotation.Nonnull`
- `javax.annotation.Nullable`

## Types

### interface `ChainSyncStorage`

```java
public interface ChainSyncStorage
```

#### Methods / Constructors

- **method** `void clearInteractionSyncData(int paramInt)`
- **method** `InteractionState getClientState()`
- **method** `InteractionEntry getInteraction(int paramInt)`
- **method** `boolean isSyncDataOutOfOrder(int paramInt)`
- **method** `void putInteractionSyncData(int paramInt, InteractionSyncData paramInteractionSyncData)`
- **method** `void setClientState(InteractionState paramInteractionState)`
- **method** `void syncFork(@Nonnull Ref<EntityStore> paramRef, @Nonnull InteractionManager paramInteractionManager, @Nonnull SyncInteractionChain paramSyncInteractionChain)`
- **method** `void updateSyncPosition(int paramInt)`

