# server/npc/commands/NPCBlackboardCommand$ViewCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBlackboardCommand$ViewCommand.java`

## Types

### class `ViewCommand`

```java
public class ViewCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Blackboard blackboard`
- `String blockSetId`
- `IntList blockSets`
- `RequiredArg<RelativeChunkPosition> chunkArg`  
  _final_
- `Vector2i chunkPosition`
- `Int2IntMap counts`
- `Set<Ref<EntityStore>> entities`
- `int i`
- `int i`
- `Message msg`
- `NPCEntity npc`
- `StringBuilder sb`
- `BitSet searchedBlockSets`
- `boolean subsequent`
- `BlockTypeView view`
- `long viewIndex`
- `int viewX`
- `int viewZ`

#### Methods / Constructors

- **ctor** `append(" No partial view exists")`
- **ctor** `append(" Searched BlockSets: [ ")`
- **ctor** `append(", ")`
- **ctor** `append("] ")`
- **ctor** `append("!!!INVALID ENTITY!!!")`
- **ctor** `append("!!!NON-NPC ENTITY!!!\n")`
- **ctor** `append("\n BlockSets: [ ")`
- **ctor** `append(", ")`
- **ctor** `append(blockSetId)`
- **ctor** `append(" ]\n")`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(i = searchedBlockSets.nextSetBit(0)`
- **ctor** `for(int i = 0; i < blockSets.size()`
- **ctor** `getAllBlockSets()`
- **ctor** `getBlackboardBlockTypeSets()`
- **ctor** `getBlockSetCounts()`
- **ctor** `getEntities()`
- **ctor** `getId()`
- **ctor** `getView(BlockTypeView.class, viewIndex)`
- **ctor** `if(view == null)`
- **ctor** `if(subsequent)`
- **ctor** `if(i == Integer.MAX_VALUE)`
- **ctor** `if(npc == null)`
- **ctor** `if(i > 0)`
- **ctor** `indexView(chunkPosition.x, chunkPosition.y)`
- **ctor** `insert("\n")`
- **ctor** `insert(", ")`
- **ctor** `insert(", ")`
- **ctor** `insert(blockSetId)`
- **ctor** `insert(" ]\n")`
- **ctor** `param("z", viewZ)`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("View (")`
- **ctor** `super("view", "server.commands.npc.blackboard.view.desc")`
- **method** `public ViewCommand()`
- **ctor** `withRequiredArg("chunk", "server.commands.npc.blackboard.view.chunk.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`
- **ctor** `xOfViewIndex(viewIndex)`
- **ctor** `zOfViewIndex(viewIndex)`

