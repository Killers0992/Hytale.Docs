# server/npc/commands/NPCBlackboardCommand$ResourceViewCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBlackboardCommand$ResourceViewCommand.java`

## Types

### class `ResourceViewCommand`

```java
public class ResourceViewCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Blackboard blackboard`
- `int blockIndex`
- `BlockType blockType`
- `int blockX`
- `int blockY`
- `int blockZ`
- `RequiredArg<RelativeChunkPosition> chunkArg`  
  _final_
- `Vector2i chunkPosition`
- `Message msg`
- `NPCEntity npc`
- `StringBuilder sb`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `ResourceView view`
- `long viewIndex`
- `int viewX`
- `int viewZ`

#### Methods / Constructors

- **ctor** `append(" No resource view exists")`
- **ctor** `append('\n')`
- **ctor** `append("!!!INVALID ENTITY!!!")`
- **ctor** `append(": ")`
- **ctor** `append("!!!NON-NPC ENTITY!!!")`
- **ctor** `append('\n')`
- **ctor** `append(" ]")`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getBlockIndex()`
- **ctor** `getUuid()`
- **ctor** `getView(ResourceView.class, viewIndex)`
- **ctor** `if(view == null)`
- **ctor** `if(npc == null)`
- **ctor** `indexView(chunkPosition.x, chunkPosition.y)`
- **ctor** `insert("\n")`
- **ctor** `insert(" ]")`
- **ctor** `param("z", viewZ)`
- **method** `public ResourceViewCommand()`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("View (")`
- **ctor** `super("resourceview", "server.commands.npc.blackboard.resourceview.desc")`
- **ctor** `withRequiredArg("chunk", "server.commands.npc.blackboard.resourceview.chunk.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`
- **ctor** `xOfViewIndex(viewIndex)`
- **ctor** `zOfViewIndex(viewIndex)`

