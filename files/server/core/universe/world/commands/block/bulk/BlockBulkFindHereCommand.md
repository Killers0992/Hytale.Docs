# server/core/universe/world/commands/block/bulk/BlockBulkFindHereCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/bulk/BlockBulkFindHereCommand.java`

## Types

### class `BlockBulkFindHereCommand`

```java
public class BlockBulkFindHereCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BlockChunk blockChunk`
- `int blockId`
- `IntList blockIdList`
- `String blockName`
- `RequiredArg<String> blockTypeArg`  
  _final_
- `String blockTypeKey`
- `ChunkStore chunkComponentStore`
- `long diff`
- `BlockType findBlock`
- `AtomicInteger found`
- `SpiralIterator iterator`
- `long key`
- `int originChunkX`
- `int originChunkZ`
- `Vector3d playerPos`
- `boolean printBlockName`
- `FlagArg printNameArg`  
  _final_
- `int radius`
- `DefaultArg<Integer> radiusArg`  
  _final_
- `BlockSection section`
- `int sectionIndex`
- `long start`
- `IntOpenHashSet temp`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **method** `public BlockBulkFindHereCommand()`
- **ctor** `booleanValue()`
- **ctor** `clear()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(int sectionIndex = 0; sectionIndex < 10; sectionIndex++)`
- **ctor** `get(context)`
- **ctor** `getAsset(blockId)`
- **ctor** `getBlockIdList(blockId)`
- **ctor** `getChunkStore()`
- **ctor** `getIndex(blockTypeKey)`
- **ctor** `getPosition()`
- **ctor** `getSectionAtIndex(sectionIndex)`
- **method** `new IntOpenHashSet()`
- **ctor** `intValue()`
- **ctor** `join()`
- **ctor** `nanoTime()`
- **ctor** `next()`
- **method** `new SpiralIterator(originChunkX, originChunkZ, radius)`
- **ctor** `super("find-here", "server.commands.block.find-here.desc")`
- **ctor** `withFlagArg("print", "")`

