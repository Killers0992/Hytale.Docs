# server/core/command/commands/world/chunk/ChunkRegenerateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/chunk/ChunkRegenerateCommand.java`

## Types

### class `ChunkRegenerateCommand`

```java
public class ChunkRegenerateCommand extends AbstractWorldCommand /* */
```

#### Fields

- `long chunkIndex`
- `RequiredArg<RelativeChunkPosition> chunkPosArg`  
  _final_
- `Vector2i chunkPosition`
- `ChunkStore chunkStore`
- `Message MESSAGE_COMMANDS_CHUNK_REGENERATE_SUCCESS`  
  _final_

#### Methods / Constructors

- **method** `public ChunkRegenerateCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getChunkStore()`
- **ctor** `indexChunk(chunkPosition.x, chunkPosition.y)`
- **ctor** `super("regenerate", "server.commands.chunk.regenerate.desc", true)`
- **ctor** `translation("server.commands.chunk.regenerate.success")`
- **ctor** `withRequiredArg("x z", "server.commands.chunk.regenerate.position.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`

