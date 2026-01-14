# server/core/universe/world/commands/block/bulk/BlockBulkReplaceCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/bulk/BlockBulkReplaceCommand.java`

## Types

### class `BlockBulkReplaceCommand`

```java
public class BlockBulkReplaceCommand extends AbstractPlayerCommand
```

#### Fields

- `BlockChunk blockChunk`
- `return blockIdList`
- `String blockName`
- `ChunkStore chunkComponentStore`
- `int chunkX`
- `int chunkY`
- `int chunkZ`
- `long diff`
- `RequiredArg<String> findArg`  
  _final_
- `BlockType findBlock`
- `int findBlockId`
- `IntList findBlockIdList`
- `String findBlockTypeKey`
- `IntArrayList intArrayList`
- `IntList intList`
- `return intList`
- `SpiralIterator iterator`
- `long key`
- `String newBlockRotation`
- `int originChunkX`
- `int originChunkZ`
- `Vector3d playerPos`
- `int radius`
- `RequiredArg<Integer> radiusArg`  
  _final_
- `RequiredArg<String> replaceArg`  
  _final_
- `int replaceBlockId`
- `IntList replaceBlockIdList`
- `String replaceBlockTypeKey`
- `AtomicInteger replaced`
- `RotationTuple[] rotations`
- `BlockSection section`
- `int sectionIndex`
- `long start`
- `IntOpenHashSet temp`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `add(blockId)`
- **method** `new AtomicInteger()`
- **method** `public BlockBulkReplaceCommand()`
- **method** `IntList createNESWRotationLists(@Nonnull BlockType block, @Nonnull IntList blockIdList)`  
  _static_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(int sectionIndex = 0; sectionIndex < 10; sectionIndex++)`
- **ctor** `for(RotationTuple rp : rotations)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getAsset(blockId)`
- **ctor** `getBlockIdList(findBlockId)`
- **ctor** `getBlockIdList(replaceBlockId)`
- **method** `IntList getBlockIdList(int blockId)`  
  _static_
- **ctor** `getChunkStore()`
- **ctor** `getId()`
- **ctor** `getIndex(findBlockTypeKey)`
- **ctor** `getIndex(replaceBlockTypeKey)`
- **ctor** `getPosition()`
- **ctor** `getRotations()`
- **ctor** `getSectionAtIndex(sectionIndex)`
- **method** `new IntArrayList()`
- **method** `new IntOpenHashSet()`
- **ctor** `intValue()`
- **ctor** `join()`
- **ctor** `nanoTime()`
- **ctor** `next()`
- **method** `new SpiralIterator(originChunkX, originChunkZ, radius)`
- **ctor** `super("replace", "")`
- **ctor** `xOfChunkIndex(key)`
- **ctor** `zOfChunkIndex(key)`

