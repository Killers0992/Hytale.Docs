# server/npc/commands/NPCBlackboardCommand$ChunksCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBlackboardCommand$ChunksCommand.java`

## Types

### class `ChunksCommand`

```java
public class ChunksCommand extends AbstractWorldCommand /* */
```

#### Fields

- `BlockPositionProvider blockPositionProviderComponent`
- `ChunkSection chunkSectionComponent`
- `Store<ChunkStore> chunkStore`
- `int[] count`
- `int[] entryCount`
- `int index`
- `Message msg`
- `AndQuery<ChunkStore> query`
- `StringBuilder sb`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `append('\n')`
- **ctor** `append(" Chunk sections:\n")`
- **ctor** `append(z)`
- **method** `public ChunksCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `getStore()`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `param("nb", count[0])`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Blackboard chunk info:\n")`
- **ctor** `super("chunks", "server.commands.npc.blackboard.chunks.desc")`

