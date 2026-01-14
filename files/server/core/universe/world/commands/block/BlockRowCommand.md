# server/core/universe/world/commands/block/BlockRowCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/BlockRowCommand.java`

## Types

### class `BlockRowCommand`

```java
public class BlockRowCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `double ax`
- `Axis axis`
- `Vector3i axisDirection`
- `double ay`
- `double az`
- `Vector3i blockPos`
- `BlockType blockType`
- `BlockType blockType`
- `BlockType> blockTypeAssets`
- `List<BlockType> blockTypes`
- `Box boundingBox`
- `BlockBoundingBoxes> boundingBoxes`
- `long chunkIndex`
- `double dimension`
- `double distance`
- `List<String> fuzzyMatches`
- `HeadRotation headRotationComponent`
- `int i`
- `int MAX_MATCHES`  
  _final_
- `ObjectArrayList<BlockType> objectArrayList`
- `Set<String> parentKeys`
- `Vector3d playerPos`
- `String query`
- `RequiredArg<String> queryArg`  
  _final_
- `int settings`
- `int step`
- `< step`
- `TransformComponent transformComponent`
- `int x`

#### Methods / Constructors

- **ctor** `abs(direction.x)`
- **ctor** `abs(direction.y)`
- **ctor** `abs(direction.z)`
- **ctor** `add(blockType)`
- **method** `public BlockRowCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `findBlockTypes(query)`
- **method** `List<BlockType> findBlockTypes(String wildcardQuery)`  
  _private_
- **ctor** `for(x = 0; x < blockTypes.size()`
- **ctor** `for(int i = 0; i < step; i++)`
- **ctor** `for(String blockName : parentKeys)`
- **ctor** `get(i + x)`
- **ctor** `getAsset(blockName)`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAxis(direction)`
- **method** `Axis getAxis(@Nonnull Vector3i direction)`  
  _static_
- **ctor** `getBoundingBox()`
- **method** `Vector3i getDominantCardinal(@Nonnull Vector3d direction)`  
  _static_
- **ctor** `getPosition()`
- **ctor** `if(ay > az)`
- **ctor** `indexChunkFromBlock(blockPos.x, blockPos.z)`
- **ctor** `keySet()`
- **method** `new ObjectArrayList()`
- **ctor** `spawnBlocksRow(world, playerPos, axisDirection, blockTypes)`
- **method** `void spawnBlocksRow(@Nonnull World world, @Nonnull Vector3d origin, @Nonnull Vector3i direction, @Nonnull List<BlockType> blockTypes)`  
  _private_
- **ctor** `super("row", "server.commands.block.row.desc")`
- **ctor** `thenAccept(chunk -> { /* */ int settings = 196; /* */ chunk.setBlock(blockPos.x, blockPos.y, blockPos.z, blockType, 196)`
- **ctor** `toList()`
- **ctor** `toVector3i()`

