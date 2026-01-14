# server/core/command/commands/world/chunk/ChunkTrackerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/chunk/ChunkTrackerCommand.java`

## Types

### class `ChunkTrackerCommand`

```java
public class ChunkTrackerCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `ChunkStore chunkStore`
- `ChunkTracker chunkTrackerComponent`
- `String loadedWorldChunks`
- `Message MESSAGE_COMMANDS_CHUNK_TRACKER_SUMMARY`  
  _final_
- `Player playerComponent`

#### Methods / Constructors

- **method** `public ChunkTrackerCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getChunkStore()`
- **ctor** `super("tracker", "server.commands.chunk.tracker.desc")`
- **ctor** `translation("server.commands.chunkTracker.summary")`

