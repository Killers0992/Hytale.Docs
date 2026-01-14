# builtin/beds/interactions/BedInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/beds/interactions/BedInteraction.java`

## Types

### class `BedInteraction`

```java
public class BedInteraction extends SimpleBlockInteraction
```

#### Fields

- `BlockComponentChunk blockComponentChunk`
- `int blockIndex`
- `Ref<ChunkStore> blockRef`
- `Ref<ChunkStore> chunkReference`
- `Store<ChunkStore> chunkStore`
- `BuilderCodec<BedInteraction> CODEC`  
  _final_
- `Holder<ChunkStore> holder`
- `int i`
- `boolean isOwner`
- `ObjectArrayList<PlayerRespawnPointData> nearbyRespawnPointList`
- `PlayerRespawnPointData[] nearbyRespawnPoints`
- `return null`
- `UUID ownerUUID`
- `PageManager pageManager`
- `Player player`
- `PlayerRef playerRefComponent`
- `UUID playerUuid`
- `UUIDComponent playerUuidComponent`
- `int radiusLimitRespawnPoint`
- `BlockPosition rawTarget`
- `Ref<EntityStore> ref`
- `RespawnBlock respawnBlock`
- `RespawnConfig respawnConfig`
- `PlayerRespawnPointData respawnPoint`
- `Vector3i respawnPointPosition`
- `PlayerRespawnPointData[] respawnPoints`
- `BlockMountAPI.BlockMountResult result`
- `Store<EntityStore> store`
- `Vector3f whereWasHit`

#### Methods / Constructors

- **ctor** `add(respawnPoint)`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `build()`
- **ctor** `equals(ownerUUID)`
- **ctor** `for(int i = 0; i < respawnPoints.length; i++)`
- **ctor** `getBlockPosition()`
- **ctor** `getEntity()`
- **ctor** `getEntityReference(blockIndex)`
- **ctor** `getMetaObject(TARGET_BLOCK_RAW)`
- **ctor** `getNearbySavedRespawnPoints(pos, respawnBlock, respawnPoints, radiusLimitRespawnPoint)`
- **method** `PlayerRespawnPointData[] getNearbySavedRespawnPoints(@Nonnull Vector3i currentRespawnPointPosition, @Nonnull RespawnBlock respawnBlock, @Nullable PlayerRespawnPointData[] respawnPoints, int radiusLimitRespawnPoint)`  
  _private_
- **ctor** `getOwnerUUID()`
- **ctor** `getPageManager()`
- **ctor** `getRadiusLimitRespawnPoint()`
- **ctor** `getRespawnConfig()`
- **ctor** `getRespawnPoints()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `if(blockRef == null)`
- **ctor** `if(isOwner)`
- **ctor** `if(result instanceof BlockMountAPI.DidNotMount)`
- **method** `else if(result instanceof BlockMountAPI.Mounted)`
- **ctor** `if(ownerUUID != null)`
- **ctor** `if(nearbyRespawnPoints != null)`
- **ctor** `indexBlockInColumn(pos.x, pos.y, pos.z)`
- **method** `void interactWithBlock(@NonNullDecl World world, @NonNullDecl CommandBuffer<EntityStore> commandBuffer, @NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NullableDecl ItemStack itemInHand, @NonNullDecl Vector3i pos, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `mountOnBlock(ref, commandBuffer, pos, whereWasHit)`
- **ctor** `newHolder()`
- **method** `new ObjectArrayList()`
- **method** `void simulateInteractWithBlock(@NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NullableDecl ItemStack itemInHand, @NonNullDecl World world, @NonNullDecl Vector3i targetBlock)`  
  _protected_
- **ctor** `toArray(x$0 -> new PlayerRespawnPointData[x$0])`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `new Vector3f(rawTarget.x + 0.5F, rawTarget.y + 0.5F, rawTarget.z + 0.5F)`

