# server/core/command/commands/world/chunk/ChunkUnloadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/chunk/ChunkUnloadCommand.java`

## Types

### class `ChunkUnloadCommand`

```java
public class ChunkUnloadCommand extends AbstractWorldCommand /* */
```

#### Fields

- `ChunkStore chunkComponentStore`
- `RequiredArg<RelativeChunkPosition> chunkPosArg`  
  _final_
- `RelativeChunkPosition chunkPosition`
- `Ref<ChunkStore> chunkRef`
- `long indexChunk`
- `Message MESSAGE_COMMANDS_CHUNK_UNLOAD_ALREADY_UNLOADED`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_UNLOAD_SUCCESS`  
  _final_
- `Vector2i position`

#### Methods / Constructors

- **method** `public ChunkUnloadCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getChunkReference(indexChunk)`
- **ctor** `getChunkStore()`
- **ctor** `if(chunkRef == null)`
- **ctor** `indexChunk(position.x, position.y)`
- **ctor** `remove(chunkRef, RemoveReason.UNLOAD)`
- **ctor** `super("unload", "server.commands.chunk.unload.desc")`
- **ctor** `translation("server.commands.chunk.unload.alreadyUnloaded")`
- **ctor** `translation("server.commands.chunk.unload.success")`
- **ctor** `updateChunk(indexChunk)`
- **ctor** `withRequiredArg("x z", "server.commands.chunk.unload.position.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`

