# server/core/modules/prefabspawner/commands/TargetPrefabSpawnerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/prefabspawner/commands/TargetPrefabSpawnerCommand.java`

## Types

### class `TargetPrefabSpawnerCommand`

```java
abstract class TargetPrefabSpawnerCommand extends AbstractWorldCommand /* */
```

#### Fields

- `WorldChunk chunk`
- `Message MESSAGE_COMMANDS_ERRORS_PROVIDE_POSITION`  
  _final_
- `Message MESSAGE_GENERAL_BLOCK_TARGET_NOT_IN_RANGE`  
  _final_
- `Ref<EntityStore> playerRef`
- `OptionalArg<RelativeIntPosition> positionArg`  
  _final_
- `RelativeIntPosition relativePosition`
- `BlockState state`
- `Vector3i target`
- `Vector3i targetBlock`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext paramCommandContext, @Nonnull WorldChunk paramWorldChunk, @Nonnull PrefabSpawnerState paramPrefabSpawnerState)`  
  _abstract_
- **method** `new GeneralCommandException(MESSAGE_GENERAL_BLOCK_TARGET_NOT_IN_RANGE)`
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERRORS_PROVIDE_POSITION)`
- **ctor** `get(context)`
- **ctor** `getState(target.x, target.y, target.z)`
- **ctor** `if(targetBlock == null)`
- **ctor** `senderAsPlayerRef()`
- **ctor** `super(name, description)`
- **method** `public TargetPrefabSpawnerCommand(@Nonnull String name, @Nonnull String description)`
- **ctor** `translation("server.general.blockTargetNotInRange")`
- **ctor** `translation("server.commands.errors.providePosition")`
- **ctor** `withOptionalArg("position", "server.commands.prefabspawner.position.desc", ArgTypes.RELATIVE_BLOCK_POSITION)`

