# server/core/command/commands/utility/lighting/LightingInvalidateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/lighting/LightingInvalidateCommand.java`

## Types

### class `LightingInvalidateCommand`

```java
public class LightingInvalidateCommand extends AbstractWorldCommand
```

#### Fields

- `BlockChunk blockChunkComponent`
- `long chunkIndex`
- `ChunkLightingManager chunkLighting`
- `Vector3i chunkPosition`
- `Ref<ChunkStore> chunkReference`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `int chunkX`
- `int chunkY`
- `int chunkZ`
- `Store<EntityStore> entityStore`
- `Message errorMessage`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_INVALIDATED_LIGHTING`  
  _final_
- `FlagArg oneFlag`  
  _final_
- `Vector3d position`
- `Ref<EntityStore> ref`
- `BlockSection section`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addToQueue(chunkPosition)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getChunkLighting()`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getPosition()`
- **ctor** `getSectionAtBlockY(chunkY)`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `invalidateChunkSection(chunkY)`
- **ctor** `invalidateLoadedChunks()`
- **ctor** `invalidateLocalLight()`
- **method** `public LightingInvalidateCommand()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(errorMessage)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_INVALIDATED_LIGHTING)`
- **ctor** `super("invalidate", "server.commands.invalidatelighting.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.invalidatedlighting")`
- **ctor** `withFlagArg("one", "server.commands.invalidatelighting.one.desc")`
- **ctor** `xOfChunkIndex(chunkIndex)`
- **ctor** `zOfChunkIndex(chunkIndex)`

