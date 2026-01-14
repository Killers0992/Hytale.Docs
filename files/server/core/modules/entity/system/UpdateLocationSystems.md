# server/core/modules/entity/system/UpdateLocationSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/UpdateLocationSystems.java`

## Types

### class `UpdateLocationSystems`

```java
public class UpdateLocationSystems
```

#### Fields

- `WorldChunk asyncWorldChunk`
- `Vector3f bodyRotation`
- `Store<ChunkStore> chunkComponentStore`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `int chunkX`
- `int chunkZ`
- `Store<EntityStore> entityStore`
- `boolean hasOldChunk`
- `Holder<EntityStore> holder`
- `boolean isPlayer`
- `HytaleLogger LOGGER`  
  _final_
- `Message MESSAGE_GENERAL_PLAYER_IN_INVALID_CHUNK`  
  _final_
- `long newChunkIndex`
- `Ref<ChunkStore> newChunkRef`
- `EntityChunk newEntityChunkComponent`
- `WorldChunk newWorldChunkComponent`
- `Ref<ChunkStore> oldChunkRef`
- `Ref<ChunkStore> oldChunkRef`
- `int oldChunkX`
- `int oldChunkZ`
- `EntityChunk oldEntityChunkComponent`
- `WorldChunk oldWorldChunkComponent`
- `PlayerRef playerRefComponent`
- `Vector3d position`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `Vector3d targetPosition`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `World world`

#### Methods / Constructors

- **ctor** `addEntityHolder(holder)`
- **ctor** `addEntityReference(ref)`
- **ctor** `forEnclosingClass()`
- **ctor** `getChunkRef()`
- **ctor** `getChunkRef()`
- **ctor** `getChunkRef()`
- **ctor** `getChunkReference(newChunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getRotation()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `handleInvalidChunk(ref, transformComponent, isPlayer, entityComponentAccessor)`
- **method** `void handleInvalidChunk(@Nonnull Ref<EntityStore> ref, @Nonnull TransformComponent transformComponent, boolean isPlayer, @Nonnull ComponentAccessor<EntityStore> entityComponentAccessor)`  
  _static_
- **ctor** `if(world == null)`
- **ctor** `if(oldWorldChunkComponent != null)`
- **ctor** `if(!hasOldChunk || oldChunkX != chunkX || oldChunkZ != chunkZ)`
- **ctor** `if(newWorldChunkComponent == null)`
- **ctor** `if(!isPlayer)`
- **ctor** `if(!isPlayer)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **ctor** `log("Entity is in a chunk that can't be loaded! Removing! %s", transformComponent)`
- **ctor** `newHolder()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, holder, RemoveReason.UNLOAD)`
- **ctor** `removeEntityReference(ref)`
- **ctor** `sendMessage(MESSAGE_GENERAL_PLAYER_IN_INVALID_CHUNK)`
- **ctor** `setChunkLocation(newChunkRef, newWorldChunkComponent)`
- **ctor** `subtract(32.0D, 0.0D, 0.0D)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `translation("server.general.playerInInvalidChunk")`
- **method** `void updateChunk(@Nonnull Ref<EntityStore> ref, @Nonnull TransformComponent transformComponent, @Nullable Ref<ChunkStore> oldChunkRef, @Nullable Ref<ChunkStore> newChunkRef, @Nullable WorldChunk newWorldChunkComponent, @Nonnull ComponentAccessor<ChunkStore> chunkComponentStore, @Nonnull ComponentAccessor<EntityStore> entityComponentAccessor)`  
  _static_
- **ctor** `updateChunkAsync(ref, null, null, chunkComponentStore)`
- **ctor** `updateChunkAsync(ref, asyncChunkRef, asyncWorldChunk, chunkComponentStore)`
- **method** `void updateChunkAsync(@Nonnull Ref<EntityStore> ref, @Nullable Ref<ChunkStore> newChunkRef, @Nullable WorldChunk newWorldChunk, @Nonnull Store<ChunkStore> chunkComponentStore)`  
  _static_
- **ctor** `updateEntityInChunk(ref, oldChunkRef, newChunkRef, newWorldChunkComponent, chunkComponentStore, entityComponentAccessor)`
- **method** `void updateEntityInChunk(@Nonnull Ref<EntityStore> ref, @Nullable Ref<ChunkStore> oldChunkRef, @Nonnull Ref<ChunkStore> newChunkRef, @Nonnull WorldChunk newWorldChunk, @Nonnull ComponentAccessor<ChunkStore> chunkComponentStore, @Nonnull ComponentAccessor<EntityStore> entityComponentAccessor)`  
  _static_
- **ctor** `updateLocation(ref, transformComponent, world, commandBuffer)`
- **method** `void updateLocation(@Nonnull Ref<EntityStore> ref, @Nonnull TransformComponent transformComponent, @Nullable World world, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _static_

### class `SpawnSystem`

```java
static class SpawnSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `Ref<ChunkStore> chunkRef`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `getChunkRef()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `TickingSystem`

```java
static class TickingSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Ref<EntityStore> ref`
- `TransformComponent transformComponent`
- `World world`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getWorld()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `updateLocation(ref, transformComponent, world, commandBuffer)`

