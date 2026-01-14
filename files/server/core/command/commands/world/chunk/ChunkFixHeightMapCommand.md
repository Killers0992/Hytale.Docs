# server/core/command/commands/world/chunk/ChunkFixHeightMapCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/chunk/ChunkFixHeightMapCommand.java`

## Types

### class `ChunkFixHeightMapCommand`

```java
public class ChunkFixHeightMapCommand extends AbstractWorldCommand
```

#### Fields

- `ScheduledFuture[] arrayOfScheduledFuture`
- `BlockChunk blockChunkComponent`
- `long chunkIndex`
- `ChunkLightingManager chunkLighting`
- `RequiredArg<RelativeChunkPosition> chunkPosArg`  
  _final_
- `RelativeChunkPosition chunkPosition`
- `Ref<ChunkStore> chunkRef`
- `int chunkSectionY`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `int[] count`
- `Message MESSAGE_COMMANDS_CHUNK_FIXHEIGHTMAP_DONE`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_FIXHEIGHTMAP_INVALIDATING_LIGHTING`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_FIXHEIGHTMAP_LIGHTING_ERROR`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_FIXHEIGHTMAP_LIGHTING_FINISHED`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_FIXHEIGHTMAP_STARTED`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_FIXHEIGHTMAP_WAITING_FOR_LIGHTING`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_CHUNK_NOT_LOADED`  
  _final_
- `Vector2i position`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **ctor** `cancel(false)`
- **ctor** `cancel(false)`
- **method** `public ChunkFixHeightMapCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `fixHeightMap(context, world, position.x, position.y)`
- **method** `void fixHeightMap(@Nonnull CommandContext context, @Nonnull World world, int chunkX, int chunkZ)`  
  _static_
- **ctor** `for(int chunkSectionY = 0; chunkSectionY < 10; chunkSectionY++)`
- **ctor** `get(context)`
- **ctor** `getChunkLighting()`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getStore()`
- **ctor** `if(count[0] > 60)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **ctor** `invalidateLightInChunk(worldChunkComponent)`
- **ctor** `invalidateLocalLight()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHUNK_FIXHEIGHTMAP_STARTED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHUNK_FIXHEIGHTMAP_DONE)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHUNK_FIXHEIGHTMAP_INVALIDATING_LIGHTING)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHUNK_FIXHEIGHTMAP_DONE)`
- **ctor** `super("fixheight", "server.commands.chunk.fixheight.desc")`
- **ctor** `translation("server.commands.errors.chunkNotLoaded")`
- **ctor** `translation("server.commands.chunk.fixHeightMap.started")`
- **ctor** `translation("server.commands.chunk.fixHeightMap.done")`
- **ctor** `translation("server.commands.chunk.fixHeightMap.invalidatingLighting")`
- **ctor** `translation("server.commands.chunk.fixHeightMap.waitingForLighting")`
- **ctor** `translation("server.commands.chunk.fixHeightMap.lightingFinished")`
- **ctor** `translation("server.commands.chunk.fixHeightMap.lightingError")`
- **ctor** `updateChunk(chunkIndex)`
- **ctor** `updateHeightmap()`
- **ctor** `withRequiredArg("x z", "server.commands.chunk.fixheight.position.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`

