# server/core/command/commands/world/chunk/ChunkMaxSendRateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/chunk/ChunkMaxSendRateCommand.java`

## Types

### class `ChunkMaxSendRateCommand`

```java
public class ChunkMaxSendRateCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `ChunkTracker chunkTracker`
- `Message MESSAGE_COMMANDS_CHUNK_MAXSENDRATE_SEC_SET`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_MAXSENDRATE_SUMMARY`  
  _final_
- `Message MESSAGE_COMMANDS_CHUNK_MAXSENDRATE_TICK_SET`  
  _final_
- `int sec`
- `OptionalArg<Integer> secArg`  
  _final_
- `int tick`
- `OptionalArg<Integer> tickArg`  
  _final_

#### Methods / Constructors

- **method** `public ChunkMaxSendRateCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `setMaxChunksPerSecond(sec)`
- **ctor** `setMaxChunksPerTick(tick)`
- **ctor** `super("maxsendrate", "server.commands.chunk.maxsendrate.desc")`
- **ctor** `translation("server.commands.chunk.maxsendrate.sec.set")`
- **ctor** `translation("server.commands.chunk.maxsendrate.tick.set")`
- **ctor** `translation("server.commands.chunk.maxsendrate.summary")`

