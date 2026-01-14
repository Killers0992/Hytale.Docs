# server/core/command/commands/world/chunk/ChunkLightingCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/chunk/ChunkLightingCommand.java`

## Types

### class `ChunkLightingCommand`

```java
public class ChunkLightingCommand extends AbstractWorldCommand
```

#### Fields

- `BlockChunk blockChunkComponent`
- `long chunkIndex`
- `Vector2i chunkPos`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `Message MESSAGE_COMMANDS_CHUNKINFO_LOAD_USAGE`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNKINFO_SERIALIZED`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNKINFO_SERIALIZED_FAILED`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_CHUNK_NOT_LOADED`  
  _final_
- `Vector3i position`
- `RequiredArg<RelativeIntPosition> positionArg`  
  _final_
- `String s`
- `BlockSection section`

#### Methods / Constructors

- **ctor** `catch(Throwable t)`
- **method** `public ChunkLightingCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getSectionAtBlockY(position.y)`
- **ctor** `getStore()`
- **ctor** `indexChunk(chunkPos.x, chunkPos.y)`
- **ctor** `log("Failed to print chunk:", t)`
- **ctor** `octreeToString()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHUNKINFO_SERIALIZED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHUNKINFO_SERIALIZED_FAILED)`
- **ctor** `super("lighting", "server.commands.chunklighting.desc")`
- **ctor** `translation("server.commands.errors.chunkNotLoaded")`
- **ctor** `translation("server.commands.chunkinfo.load.usage")`
- **ctor** `translation("server.commands.chunkinfo.serialized")`
- **ctor** `translation("server.commands.chunkinfo.serialized.failed")`
- **ctor** `withRequiredArg("x y z", "server.commands.chunk.lighting.position.desc", ArgTypes.RELATIVE_BLOCK_POSITION)`

