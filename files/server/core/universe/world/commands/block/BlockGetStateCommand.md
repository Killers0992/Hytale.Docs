# server/core/universe/world/commands/block/BlockGetStateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/BlockGetStateCommand.java`

## Types

### class `BlockGetStateCommand`

```java
public class BlockGetStateCommand extends SimpleBlockCommand
```

#### Fields

- `Archetype<ChunkStore> archetype`
- `Component<ChunkStore>> c`
- `int i`
- `Ref<ChunkStore> ref`
- `CommandSender sender`
- `StringBuilder stateString`

#### Methods / Constructors

- **ctor** `append('\n')`
- **method** `public BlockGetStateCommand()`
- **method** `void executeWithBlock(@Nonnull CommandContext context, @Nonnull WorldChunk chunk, int x, int y, int z)`  
  _protected_
- **ctor** `for(int i = archetype.getMinIndex()`
- **ctor** `get(i)`
- **ctor** `getArchetype(ref)`
- **ctor** `getBlockComponentEntity(x, y, z)`
- **ctor** `length()`
- **ctor** `sender()`
- **method** `new StringBuilder()`
- **ctor** `super("getstate", "server.commands.block.getstate.desc")`

