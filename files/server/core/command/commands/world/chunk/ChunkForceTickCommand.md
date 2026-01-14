# server/core/command/commands/world/chunk/ChunkForceTickCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/chunk/ChunkForceTickCommand.java`

## Types

### class `ChunkForceTickCommand`

```java
public class ChunkForceTickCommand extends AbstractWorldCommand /* */
```

#### Fields

- `BlockChunk blockChunkComponent`
- `long chunkIndex`
- `RequiredArg<RelativeChunkPosition> chunkPosArg`  
  _final_
- `RelativeChunkPosition chunkPosition`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `Message MESSAGE_COMMANDS_ERRORS_CHUNK_NOT_LOADED`  
  _final_
- `Message MESSAGE_COMMANDS_FORCECHUNKTICK_BLOCKS_IN_CHUNK_TICK`  
  _final_
- `Message MESSAGE_COMMANDS_FORCECHUNKTICK_CHUNK_LOAD_USAGE`  
  _final_
- `Vector2i position`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **method** `public ChunkForceTickCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int x = 0; x < 32; x++)`
- **ctor** `for(int y = 0; y < 320; y++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **ctor** `get(context)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getStore()`
- **ctor** `indexChunk(position.x, position.y)`
- **ctor** `setTicking(x, y, z, true)`
- **ctor** `super("forcetick", "server.commands.chunk.forcetick.desc")`
- **ctor** `translation("server.commands.errors.chunkNotLoaded")`
- **ctor** `translation("server.commands.forcechunktick.chunkLoadUsage")`
- **ctor** `translation("server.commands.forcechunktick.blocksInChunkTick")`
- **ctor** `withRequiredArg("x z", "server.commands.chunk.forcetick.position.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`

