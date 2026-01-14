# server/core/command/commands/utility/StashCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/StashCommand.java`

## Types

### class `StashCommand`

```java
public class StashCommand extends AbstractPlayerCommand
```

#### Fields

- `Vector3i block`
- `BlockChunk blockChunkComponent`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `int chunkX`
- `int chunkZ`
- `int DISTANCE_MAX`  
  _final_
- `String droplist`
- `String dropList`
- `int filler`
- `ItemContainerState itemContainerState`
- `Message MESSAGE_COMMANDS_ERRORS_CHUNK_NOT_LOADED`  
  _final_
- `Message MESSAGE_COMMANDS_STASH_DROP_LIST_SET`  
  _final_
- `Message MESSAGE_COMMANDS_STASH_NO_DROP_LIST`  
  _final_
- `Message MESSAGE_GENERAL_BLOCK_TARGET_NOT_IN_RANGE`  
  _final_
- `return null`
- `return null`
- `return null`
- `BlockSection section`
- `OptionalArg<String> setArg`  
  _final_
- `BlockState state`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **ctor** `chunkCoordinate(block.x)`
- **ctor** `chunkCoordinate(block.z)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getDroplist()`
- **ctor** `getFiller(block.x, block.y, block.z)`
- **method** `ItemContainerState getItemContainerState(@Nonnull Ref<EntityStore> ref, @Nonnull World world, @Nonnull CommandContext context, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _private_
- **ctor** `getSectionAtBlockY(block.y)`
- **ctor** `getState(block.x, block.y, block.z)`
- **ctor** `getStore()`
- **ctor** `getTargetBlock(ref, 10.0D, componentAccessor)`
- **ctor** `if(droplist != null)`
- **ctor** `if(block == null)`
- **ctor** `if(filler != 0)`
- **ctor** `indexChunkFromBlock(block.x, block.z)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_STASH_DROP_LIST_SET)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_STASH_NO_DROP_LIST)`
- **ctor** `sendMessage(MESSAGE_GENERAL_BLOCK_TARGET_NOT_IN_RANGE)`
- **ctor** `setDroplist(dropList)`
- **method** `public StashCommand()`
- **ctor** `super("stash", "server.commands.stash.getDroplist.desc")`
- **ctor** `translation("server.commands.errors.chunkNotLoaded")`
- **ctor** `translation("server.commands.stash.droplistSet")`
- **ctor** `translation("server.commands.stash.noDroplist")`
- **ctor** `translation("server.general.blockTargetNotInRange")`
- **ctor** `unpackX(filler)`
- **ctor** `unpackY(filler)`
- **ctor** `unpackZ(filler)`

