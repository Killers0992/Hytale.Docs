# builtin/blockspawner/command/BlockSpawnerSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blockspawner/command/BlockSpawnerSetCommand.java`

## Types

### class `BlockSpawnerSetCommand`

```java
public class BlockSpawnerSetCommand extends AbstractWorldCommand
```

#### Fields

- `SingleArgumentType<BlockSpawnerTable> BLOCK_SPAWNER_ASSET_TYPE`  
  _final_
- `Ref<ChunkStore> blockRef`
- `RequiredArg<BlockSpawnerTable> blockSpawnerIdArg`  
  _final_
- `WorldChunk chunk`
- `FlagArg ignoreChecksFlag`  
  _final_
- `String[] input`
- `Message MESSAGE_COMMANDS_ERRORS_PROVIDE_POSITION`  
  _final_
- `Message MESSAGE_GENERAL_BLOCK_TARGET_NOT_IN_RANGE`  
  _final_
- `Vector3i position`
- `OptionalArg<RelativeIntPosition> positionArg`  
  _final_
- `Ref<EntityStore> ref`
- `RelativeIntPosition relativePosition`
- `String spawnerId`
- `BlockSpawner spawnerState`
- `Vector3i targetBlock`

#### Methods / Constructors

- **method** `new AssetArgumentType("server.commands.parsing.argtype.asset.blockspawnertable.name", BlockSpawnerTable.class, "server.commands.parsing.argtype.asset.blockspawnertable.usage")`
- **method** `public BlockSpawnerSetCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `new GeneralCommandException(MESSAGE_GENERAL_BLOCK_TARGET_NOT_IN_RANGE)`
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERRORS_PROVIDE_POSITION)`
- **ctor** `get(context)`
- **ctor** `getBlockComponentEntity(position.x, position.y, position.z)`
- **ctor** `getId()`
- **ctor** `if(targetBlock == null)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(spawnerState == null)`
- **ctor** `if(spawnerId == null)`
- **ctor** `markNeedsSaving()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `setBlockSpawnerId(spawnerId)`
- **ctor** `super("set", "server.commands.blockspawner.set.desc")`
- **ctor** `translation("server.general.blockTargetNotInRange")`
- **ctor** `translation("server.commands.errors.providePosition")`
- **ctor** `withFlagArg("ignoreChecks", "server.commands.blockspawner.arg.ignoreChecks")`
- **ctor** `withOptionalArg("position", "server.commands.blockspawner.position.desc", ArgTypes.RELATIVE_BLOCK_POSITION)`

