# server/core/universe/world/commands/block/bulk/BlockBulkFindCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/bulk/BlockBulkFindCommand.java`

## Types

### class `BlockBulkFindCommand`

```java
public class BlockBulkFindCommand extends AbstractWorldCommand
```

#### Fields

- `int baseChunkX`
- `int baseChunkZ`
- `BlockChunk blockChunk`
- `int blockId`
- `RequiredArg<String> blockTypeArg`  
  _final_
- `String blockTypeKey`
- `ChunkStore chunkComponentStore`
- `int chunkX`
- `RequiredArg<IntCoord> chunkXArg`  
  _final_
- `int chunkY`
- `int chunkZ`
- `RequiredArg<IntCoord> chunkZArg`  
  _final_
- `int count`
- `RequiredArg<Integer> countArg`  
  _final_
- `long diff`
- `int[] found`
- `IntList idAsList`
- `SpiralIterator iterator`
- `long key`
- `break label26`
- `Message MESSAGE_COMMANDS_BLOCK_FIND_DONE`  
  _final_
- `Message MESSAGE_COMMANDS_BLOCK_FIND_TIME_OUT`  
  _final_
- `int originChunkX`
- `int originChunkZ`
- `Vector3d playerPos`
- `Ref<EntityStore> playerRef`
- `IntCoord relChunkX`
- `IntCoord relChunkZ`
- `BlockSection section`
- `int sectionIndex`
- `CommandSender sender`
- `long start`
- `IntOpenHashSet temp`
- `int tested`
- `int timeout`
- `RequiredArg<Integer> timeoutArg`  
  _final_
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `public BlockBulkFindCommand()`
- **ctor** `clear()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int sectionIndex = 0; sectionIndex < 10; sectionIndex++)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getChunkStore()`
- **ctor** `getIndex(blockTypeKey)`
- **ctor** `getPosition()`
- **ctor** `getSectionAtIndex(sectionIndex)`
- **ctor** `if(playerRef != null)`
- **method** `new IntOpenHashSet()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `join()`
- **ctor** `nanoTime()`
- **ctor** `next()`
- **ctor** `resolveXZ(baseChunkX)`
- **ctor** `resolveXZ(baseChunkZ)`
- **ctor** `sender()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BLOCK_FIND_TIME_OUT)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BLOCK_FIND_DONE)`
- **ctor** `singleton(blockId)`
- **method** `new SpiralIterator(originChunkX, originChunkZ, SpiralIterator.MAX_RADIUS)`
- **ctor** `super("find", "server.commands.find.desc", true)`
- **ctor** `translation("server.commands.block.find.timeout")`
- **ctor** `translation("server.commands.block.find.done")`
- **ctor** `xOfChunkIndex(key)`
- **ctor** `zOfChunkIndex(key)`

