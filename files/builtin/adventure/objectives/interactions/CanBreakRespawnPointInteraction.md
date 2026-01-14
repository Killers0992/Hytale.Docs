# builtin/adventure/objectives/interactions/CanBreakRespawnPointInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/interactions/CanBreakRespawnPointInteraction.java`

## Types

### class `CanBreakRespawnPointInteraction`

```java
public class CanBreakRespawnPointInteraction extends SimpleBlockInteraction
```

#### Fields

- `BlockComponentChunk blockComp`
- `Ref<ChunkStore> blockEntity`
- `Ref<ChunkStore> chunk`
- `ChunkStore chunkStore`
- `BuilderCodec<CanBreakRespawnPointInteraction> CODEC`  
  _final_
- `UUID ownerUUID`
- `RespawnBlock respawnState`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getChunkStore()`
- **ctor** `getOwnerUUID()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(chunk == null)`
- **ctor** `if(blockComp == null)`
- **ctor** `if(blockEntity == null)`
- **ctor** `if(respawnState == null)`
- **ctor** `if(uuidComponent == null)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_

