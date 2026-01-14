# server/core/universe/world/commands/block/BlockInspectFillerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/BlockInspectFillerCommand.java`

## Types

### class `BlockInspectFillerCommand`

```java
public class BlockInspectFillerCommand extends AbstractPlayerCommand
```

#### Fields

- `int blockId`
- `BlockSection blockSection`
- `BlockType blockType`
- `BlockType> blockTypeMap`
- `Box boundingBox`
- `int bx`
- `int by`
- `int bz`
- `Store<ChunkStore> chunkStore`
- `int chunkX`
- `int chunkY`
- `int chunkZ`
- `Vector3f colour`
- `int filler`
- `int fillerX`
- `int fillerY`
- `int fillerZ`
- `BlockBoundingBoxes hitbox`
- `BlockBoundingBoxes> hitboxMap`
- `int idx`
- `int maxX`
- `int maxY`
- `int maxZ`
- `Message MESSAGE_COMMANDS_BLOCK_INSPECT_FILLER_DONE`  
  _final_
- `Message MESSAGE_COMMANDS_BLOCK_INSPECT_FILLER_NO_BLOCKS`  
  _final_
- `int minX`
- `int minY`
- `int minZ`
- `Vector3d offset`
- `Vector3d pos`
- `Vector3d position`
- `BlockBoundingBoxes.RotatedVariantBoxes rotatedHitbox`
- `int rotation`
- `TransformComponent transformComponent`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `add(offset)`
- **method** `public BlockInspectFillerCommand()`
- **ctor** `chunkCoordinate(x)`
- **ctor** `chunkCoordinate(y)`
- **ctor** `chunkCoordinate(z)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(int idx = 0; idx < 32768; idx++)`
- **ctor** `get(idx)`
- **ctor** `get(rotation)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getBoundingBox()`
- **ctor** `getFiller(idx)`
- **ctor** `getPosition()`
- **ctor** `getRotationIndex(idx)`
- **ctor** `if(blockSection == null)`
- **ctor** `if(blockType != null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BLOCK_INSPECT_FILLER_NO_BLOCKS)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BLOCK_INSPECT_FILLER_DONE)`
- **ctor** `setPermissionGroup(null)`
- **ctor** `super("inspectfiller", "server.commands.block.inspectfiller.desc")`
- **ctor** `thenAcceptAsync(chunk -> { /* */ Store<ChunkStore> chunkStore = chunk.getStore()`
- **ctor** `translation("server.commands.block.inspectfiller.done")`
- **ctor** `translation("server.commands.block.inspectfiller.noblocks")`
- **ctor** `unpackX(filler)`
- **ctor** `unpackY(filler)`
- **ctor** `unpackZ(filler)`
- **method** `new Vector3d(bx, by, bz)`
- **method** `new Vector3f()`
- **ctor** `xFromIndex(idx)`
- **ctor** `yFromIndex(idx)`
- **ctor** `zFromIndex(idx)`

