# server/core/command/commands/world/chunk/ChunkResendCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/chunk/ChunkResendCommand.java`

## Types

### class `ChunkResendCommand`

```java
public class ChunkResendCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `BlockChunk blockChunkComponent`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `ChunkTracker chunkTrackerComponent`
- `int chunkX`
- `int chunkZ`
- `FlagArg clearCacheArg`  
  _final_
- `SpiralIterator iterator`
- `Message MESSAGE_COMMANDS_CHUNK_RESEND_UNLOADED_ALL`  
  _final_
- `Player playerComponent`
- `Vector3d position`
- `TransformComponent transformComponent`
- `int y`

#### Methods / Constructors

- **method** `public ChunkResendCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int y = 0; y < 10; y++)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getPosition()`
- **ctor** `getStore()`
- **ctor** `if(blockChunkComponent != null)`
- **ctor** `invalidateChunkSection(y)`
- **ctor** `next()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHUNK_RESEND_UNLOADED_ALL)`
- **ctor** `super("resend", "server.commands.chunk.resend.desc")`
- **ctor** `translation("server.commands.chunk.resend.unloadedAll")`
- **ctor** `unloadAll(playerRef)`
- **ctor** `withFlagArg("clearcache", "server.commands.chunk.resend.clearcache.desc")`

