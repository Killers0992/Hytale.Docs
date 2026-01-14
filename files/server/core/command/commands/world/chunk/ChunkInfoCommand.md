# server/core/command/commands/world/chunk/ChunkInfoCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/chunk/ChunkInfoCommand.java`

## Types

### class `ChunkInfoCommand`

```java
public class ChunkInfoCommand extends AbstractWorldCommand
```

#### Fields

- `BlockChunk blockChunkComponent`
- `BlockSection blockSection`
- `BlockComponentChunk blockStateChunk`
- `long chunkIndex`
- `RequiredArg<RelativeChunkPosition> chunkPosArg`  
  _final_
- `RelativeChunkPosition chunkPosition`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `EntityChunk entityChunk`
- `int i`
- `Message MESSAGE_COMMANDS_CHUNKINFO_LOAD_USAGE`  
  _final_
- `Message MESSAGE_GENERAL_CHUNK_NOT_LOADED`  
  _final_
- `Message msg`
- `Vector2i position`
- `BlockSection section`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **method** `public ChunkInfoCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int i = 0; i < 10; i++)`
- **ctor** `get(context)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getSectionAtIndex(i)`
- **ctor** `getStore()`
- **ctor** `if(section instanceof BlockSection)`
- **ctor** `if(blockStateChunk != null && entityChunk != null)`
- **ctor** `indexChunk(position.x, position.y)`
- **ctor** `sendMessage(msg)`
- **ctor** `super("info", "server.commands.chunk.info.desc")`
- **ctor** `translation("server.general.chunkNotLoaded")`
- **ctor** `translation("server.commands.chunkinfo.load.usage")`
- **ctor** `withRequiredArg("x z", "server.commands.chunk.info.position.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`

