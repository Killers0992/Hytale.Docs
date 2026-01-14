# server/core/universe/world/commands/block/BlockGetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/BlockGetCommand.java`

## Types

### class `BlockGetCommand`

```java
public class BlockGetCommand extends SimpleBlockCommand
```

#### Fields

- `int blockId`
- `BlockType blockType`
- `CommandSender sender`
- `int support`

#### Methods / Constructors

- **method** `public BlockGetCommand()`
- **method** `void executeWithBlock(@Nonnull CommandContext context, @Nonnull WorldChunk chunk, int x, int y, int z)`  
  _protected_
- **ctor** `getAsset(blockId)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getSupportValue(x, y, z)`
- **ctor** `sender()`
- **ctor** `super("get", "server.commands.block.get.desc")`

