# server/core/universe/world/commands/block/BlockInspectPhysicsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/BlockInspectPhysicsCommand.java`

## Types

### class `BlockInspectPhysicsCommand`

```java
public class BlockInspectPhysicsCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `boolean all`
- `FlagArg ALL`  
  _final_
- `BlockType block`
- `BlockPhysics blockPhysics`
- `int bx`
- `int by`
- `int bz`
- `Store<ChunkStore> chunkStore`
- `int chunkX`
- `int chunkY`
- `int chunkZ`
- `Vector3f colour`
- `int idx`
- `float len`
- `Message MESSAGE_COMMANDS_BLOCK_INSPECT_PHYS_DONE`  
  _final_
- `Message MESSAGE_COMMANDS_BLOCK_INSPECT_PHYS_NO_BLOCKS`  
  _final_
- `Vector3d offset`
- `Vector3d pos`
- `Vector3d position`
- `int supportValue`
- `TransformComponent transformComponent`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `add(offset)`
- **method** `public BlockInspectPhysicsCommand()`
- **ctor** `booleanValue()`
- **ctor** `chunkCoordinate(x)`
- **ctor** `chunkCoordinate(y)`
- **ctor** `chunkCoordinate(z)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(int idx = 0; idx < 32768; idx++)`
- **ctor** `get(idx)`
- **ctor** `getMaxSupportDistance()`
- **ctor** `getPosition()`
- **ctor** `if(blockPhysics == null)`
- **ctor** `if(supportValue == 15)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BLOCK_INSPECT_PHYS_NO_BLOCKS)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BLOCK_INSPECT_PHYS_DONE)`
- **ctor** `setPermissionGroup(null)`
- **ctor** `super("inspectphys", "server.commands.block.inspectphys.desc")`
- **ctor** `thenAcceptAsync(chunk -> { /* */ Store<ChunkStore> chunkStore = chunk.getStore()`
- **ctor** `translation("server.commands.block.inspectphys.noblocks")`
- **ctor** `translation("server.commands.block.inspectphys.done")`
- **method** `new Vector3d(bx, by, bz)`
- **method** `new Vector3f(0.0F, 1.0F, 0.0F)`
- **method** `new Vector3f(1.0F, 1.0F, 0.0F)`
- **method** `new Vector3f(len, 0.0F, 1.0F - len)`
- **method** `new Vector3f(0.0F, 1.0F, 1.0F)`
- **ctor** `withFlagArg("all", "")`
- **ctor** `xFromIndex(idx)`
- **ctor** `yFromIndex(idx)`
- **ctor** `zFromIndex(idx)`

