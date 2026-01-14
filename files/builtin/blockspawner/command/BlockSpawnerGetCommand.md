# builtin/blockspawner/command/BlockSpawnerGetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blockspawner/command/BlockSpawnerGetCommand.java`

## Types

### class `BlockSpawnerGetCommand`

```java
public class BlockSpawnerGetCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Ref<ChunkStore> blockRef`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `Message MESSAGE_COMMANDS_BLOCK_SPAWNER_NO_BLOCK_SPAWNER_SET`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_PROVIDE_POSITION`  
  _final_
- `Message MESSAGE_GENERAL_BLOCK_TARGET_NOT_IN_RANGE`  
  _final_
- `Vector3i position`
- `OptionalArg<RelativeIntPosition> positionArg`  
  _final_
- `Ref<EntityStore> ref`
- `RelativeIntPosition relativePosition`
- `BlockSpawner spawnerState`
- `Vector3i targetBlock`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **method** `public BlockSpawnerGetCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `new GeneralCommandException(MESSAGE_GENERAL_BLOCK_TARGET_NOT_IN_RANGE)`
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERRORS_PROVIDE_POSITION)`
- **ctor** `get(context)`
- **ctor** `getBlockComponentEntity(position.x, position.y, position.z)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `if(targetBlock == null)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(spawnerState == null)`
- **ctor** `indexChunkFromBlock(position.x, position.z)`
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BLOCK_SPAWNER_NO_BLOCK_SPAWNER_SET)`
- **ctor** `super("get", "server.commands.blockspawner.get.desc")`
- **ctor** `translation("server.general.blockTargetNotInRange")`
- **ctor** `translation("server.commands.errors.providePosition")`
- **ctor** `translation("server.commands.blockspawner.noBlockSpawnerSet")`
- **ctor** `withOptionalArg("position", "server.commands.blockspawner.position.desc", ArgTypes.RELATIVE_BLOCK_POSITION)`

