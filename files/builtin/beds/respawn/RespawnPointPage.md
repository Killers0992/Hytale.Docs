# builtin/beds/respawn/RespawnPointPage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/beds/respawn/RespawnPointPage.java`

## Types

### class `RespawnPointPage`

```java
abstract class RespawnPointPage extends InteractiveCustomUIPage<RespawnPointPage.RespawnPointEventData>
```

#### Fields

- `String action`  
  _private_
- `String ACTION_CANCEL`  
  _final_
- `double blockCenterDepthOffset`
- `double blockCenterWidthOffset`
- `BlockComponentChunk blockComponentChunk`
- `Ref<ChunkStore> blockRef`
- `BlockType blockType`
- `WorldChunk chunk`
- `Ref<ChunkStore> chunkReference`
- `ChunkStore chunkStore`
- `BuilderCodec<RespawnPointEventData> CODEC`  
  _final_
- `UICommandBuilder commandBuilder`
- `Box hitbox`
- `int i`
- `int i`
- `int index`  
  _private_
- `String indexStr`  
  _private_
- `int j`
- `String KEY_ACTION`  
  _final_
- `String KEY_INDEX`  
  _final_
- `String KEY_RESPAWN_POINT_NAME`  
  _final_
- `PlayerWorldData perWorldData`
- `Player playerComponent`
- `Vector3i position`
- `int RESPAWN_NAME_MAX_LENGTH`  
  _final_
- `RespawnBlock respawnBlock`
- `PlayerRespawnPointData respawnPoint`
- `PlayerRespawnPointData respawnPointData`
- `String respawnPointName`  
  _private_
- `PlayerRespawnPointData[] respawnPoints`
- `return respawnPoints`
- `return respawnPoints`
- `PlayerRespawnPointData respawnPointToRemove`
- `Vector3d respawnPosition`
- `int rotationIndex`
- `PlayerRespawnPointData savedRespawnPointData`
- `World world`
- `WorldChunk worldChunk`

#### Methods / Constructors

- **method** `void build(@Nonnull Ref<EntityStore> paramRef, @Nonnull UICommandBuilder paramUICommandBuilder, @Nonnull UIEventBuilder paramUIEventBuilder, @Nonnull Store<EntityStore> paramStore)`  
  _abstract_
- **ctor** `build()`
- **method** `void displayError(@Nonnull Message errorMessage)`  
  _protected_
- **ctor** `for(int i = 0; i < respawnPoints.length;)`
- **ctor** `for(int i = 0; i < respawnPointsToRemove.length; i++)`
- **ctor** `for(int j = 0; j < respawnPoints.length; j++)`
- **method** `String getAction()`  
  _public_
- **ctor** `getBlockPosition()`
- **ctor** `getBoundingBox()`
- **ctor** `getChunkStore()`
- **method** `int getIndex()`  
  _public_
- **method** `String getRespawnPointName()`  
  _public_
- **ctor** `getRotationIndex(blockPosition.x, blockPosition.y, blockPosition.z)`
- **ctor** `getWorld()`
- **method** `PlayerRespawnPointData[] handleRespawnPointsToRemove(@Nonnull PlayerRespawnPointData[] respawnPoints, @Nullable PlayerRespawnPointData[] respawnPointsToRemove, @Nonnull World world)`  
  _private_
- **ctor** `if(respawnPoints != null)`
- **ctor** `if(respawnPointsToRemove == null || respawnPointsToRemove.length == 0)`
- **ctor** `if(chunkReference != null)`
- **ctor** `if(blockRef != null)`
- **ctor** `markNeedsSaving()`
- **ctor** `markNeedsSaving()`
- **ctor** `parseInt(s)`
- **method** `new PlayerRespawnPointData(blockPosition, respawnPosition, respawnPointName)`
- **method** `public RespawnPointPage(@Nonnull PlayerRef playerRef, InteractionType interactionType)`
- **ctor** `sendUpdate(commandBuilder)`
- **ctor** `set("#Error.Visible", true)`
- **ctor** `set("#Error.Text", errorMessage)`
- **ctor** `setName(respawnPointName)`
- **ctor** `setOwnerUUID(null)`
- **ctor** `setPage(ref, store, Page.None)`
- **ctor** `setPage(ref, store, Page.None)`
- **method** `void setRespawnPointForPlayer(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull Vector3i blockPosition, @Nonnull RespawnBlock respawnBlock, @Nonnull String respawnPointName, @Nullable PlayerRespawnPointData... respawnPointsToRemove)`  
  _protected_
- **ctor** `trim()`
- **method** `new UICommandBuilder()`

### class `RespawnPointEventData`

```java
static class RespawnPointEventData
```

#### Fields

- `String action`  
  _private_
- `String ACTION_CANCEL`  
  _final_
- `BuilderCodec<RespawnPointEventData> CODEC`  
  _final_
- `int index`  
  _private_
- `String indexStr`  
  _private_
- `String KEY_ACTION`  
  _final_
- `String KEY_INDEX`  
  _final_
- `String KEY_RESPAWN_POINT_NAME`  
  _final_
- `String respawnPointName`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getAction()`  
  _public_
- **method** `int getIndex()`  
  _public_
- **method** `String getRespawnPointName()`  
  _public_
- **ctor** `parseInt(s)`

