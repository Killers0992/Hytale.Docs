# server/core/command/commands/world/chunk/ChunkMarkSaveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/chunk/ChunkMarkSaveCommand.java`

## Types

### class `ChunkMarkSaveCommand`

```java
public class ChunkMarkSaveCommand extends AbstractWorldCommand /* */
```

#### Fields

- `long chunkIndex`
- `RequiredArg<RelativeChunkPosition> chunkPosArg`  
  _final_
- `RelativeChunkPosition chunkPosition`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `Message MESSAGE_COMMANDS_CHUNK_LOAD_LOADING`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_MARKSAVE_LOADED`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_MARKSAVE_MARKING_ALREADY_LOADED`  
  _final_
- `Vector2i position`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **method** `public ChunkMarkSaveCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getStore()`
- **ctor** `indexChunk(position.x, position.y)`
- **ctor** `markNeedsSaving()`
- **ctor** `super("marksave", "server.commands.chunk.marksave.desc")`
- **ctor** `translation("server.commands.chunk.marksave.markingAlreadyLoaded")`
- **ctor** `translation("server.commands.chunk.load.loading")`
- **ctor** `translation("server.commands.chunk.marksave.loaded")`
- **ctor** `withRequiredArg("x z", "server.commands.chunk.marksave.position.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`

