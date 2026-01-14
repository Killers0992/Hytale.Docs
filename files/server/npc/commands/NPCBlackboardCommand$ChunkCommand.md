# server/npc/commands/NPCBlackboardCommand$ChunkCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBlackboardCommand$ChunkCommand.java`

## Types

### class `ChunkCommand`

```java
public class ChunkCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Vector3i blockPosition`
- `long chunkIndex`
- `Ref<ChunkStore> chunkSection`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `BlockPositionProvider entry`
- `int i`
- `Message msg`
- `Vector3i position`
- `RequiredArg<RelativeIntPosition> positionArg`  
  _final_
- `StringBuilder sb`
- `BitSet searchedBlockSets`
- `boolean subsequent`

#### Methods / Constructors

- **ctor** `append(" Partial blackboard grid coordinates: ")`
- **ctor** `append(", ")`
- **ctor** `append('\n')`
- **ctor** `append(" Chunk not loaded")`
- **ctor** `append(" No entry exists")`
- **ctor** `append(" Searched BlockSets: [ ")`
- **ctor** `append(", ")`
- **ctor** `append(" ]\n Entries:\n")`
- **ctor** `append("\n Blocks:\n")`
- **method** `public ChunkCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(i = searchedBlockSets.nextSetBit(0)`
- **ctor** `getChunkSectionReference(position.x, position.y, position.z)`
- **ctor** `getChunkStore()`
- **ctor** `getSearchedBlockSets()`
- **ctor** `getStore()`
- **ctor** `if(chunkSection == null)`
- **ctor** `if(entry == null)`
- **ctor** `if(subsequent)`
- **ctor** `if(i == Integer.MAX_VALUE)`
- **ctor** `indexChunk(position.x, position.z)`
- **ctor** `insert("\n")`
- **ctor** `insert(", ")`
- **ctor** `insert("\n")`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Blackboard chunk entry " + chunkIndex)`
- **ctor** `super("chunk", "server.commands.npc.blackboard.chunk.desc")`
- **ctor** `withRequiredArg("position", "server.commands.npc.blackboard.chunk.position.desc", ArgTypes.RELATIVE_BLOCK_POSITION)`

