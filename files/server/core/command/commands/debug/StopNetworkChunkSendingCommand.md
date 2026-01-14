# server/core/command/commands/debug/StopNetworkChunkSendingCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/StopNetworkChunkSendingCommand.java`

## Types

### class `StopNetworkChunkSendingCommand`

```java
public class StopNetworkChunkSendingCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `ChunkTracker chunkTrackerComponent`
- `PlayerRef playerRefComponent`
- `RequiredArg<Boolean> sendNetworkChunksArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `if(chunkTrackerComponent == null)`
- **method** `public StopNetworkChunkSendingCommand()`
- **ctor** `super("networkChunkSending", "Stop sending chunks over the network")`

