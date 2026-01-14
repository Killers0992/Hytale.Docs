# server/core/command/commands/world/chunk/ChunkLoadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/chunk/ChunkLoadCommand.java`

## Types

### class `ChunkLoadCommand`

```java
public class ChunkLoadCommand extends AbstractWorldCommand
```

#### Fields

- `long chunkIndex`
- `RequiredArg<RelativeChunkPosition> chunkPosArg`  
  _final_
- `RelativeChunkPosition chunkPosition`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `FlagArg markDirtyArg`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_LOAD_ALREADY_LOADED`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_LOAD_LOADED`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_LOAD_LOADING`  
  _final_
- `Vector2i position`

#### Methods / Constructors

- **method** `public ChunkLoadCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `indexChunk(position.x, position.y)`
- **ctor** `super("load", "server.commands.chunk.load.desc")`
- **ctor** `translation("server.commands.chunk.load.alreadyLoaded")`
- **ctor** `translation("server.commands.chunk.load.loading")`
- **ctor** `translation("server.commands.chunk.load.loaded")`
- **ctor** `withFlagArg("markdirty", "server.commands.chunk.load.markdirty.desc")`
- **ctor** `withRequiredArg("x z", "server.commands.chunk.load.position.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`

