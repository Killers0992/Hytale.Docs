# server/core/universe/world/commands/block/BlockInspectRotationCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/BlockInspectRotationCommand.java`

## Types

### class `BlockInspectRotationCommand`

```java
public class BlockInspectRotationCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `int blockId`
- `BlockSection blockSection`
- `BlockType blockType`
- `BlockType> blockTypeMap`
- `int bx`
- `int by`
- `int bz`
- `Store<ChunkStore> chunkStore`
- `int chunkX`
- `int chunkY`
- `int chunkZ`
- `Vector3f colour`
- `int idx`
- `Message MESSAGE_COMMANDS_BLOCK_INSPECT_ROTATION_DONE`  
  _final_
- `Message MESSAGE_COMMANDS_BLOCK_INSPECT_ROTATION_NO_BLOCKS`  
  _final_
- `Vector3d offset`
- `Vector3d pos`
- `Vector3d position`
- `RotationTuple rotation`
- `TransformComponent transformComponent`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `add(offset)`
- **method** `public BlockInspectRotationCommand()`
- **ctor** `chunkCoordinate(x)`
- **ctor** `chunkCoordinate(y)`
- **ctor** `chunkCoordinate(z)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(int idx = 0; idx < 32768; idx++)`
- **ctor** `get(idx)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAssetMap()`
- **ctor** `getPosition()`
- **ctor** `getRotation(idx)`
- **ctor** `if(blockSection == null)`
- **ctor** `if(blockType != null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BLOCK_INSPECT_ROTATION_NO_BLOCKS)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BLOCK_INSPECT_ROTATION_DONE)`
- **ctor** `setPermissionGroup(null)`
- **ctor** `super("inspectrotation", "server.commands.block.inspectrotation.desc")`
- **ctor** `thenAcceptAsync(chunk -> { /* */ Store<ChunkStore> chunkStore = chunk.getStore()`
- **ctor** `translation("server.commands.block.inspectrotation.noblocks")`
- **ctor** `translation("server.commands.block.inspectrotation.done")`
- **method** `new Vector3d(bx, by, bz)`
- **method** `new Vector3f()`
- **ctor** `xFromIndex(idx)`
- **ctor** `yFromIndex(idx)`
- **ctor** `zFromIndex(idx)`

