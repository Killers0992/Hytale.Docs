# server/core/universe/world/commands/block/BlockSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/BlockSetCommand.java`

## Types

### class `BlockSetCommand`

```java
public class BlockSetCommand extends SimpleBlockCommand
```

#### Fields

- `RequiredArg<BlockType> blockArg`  
  _final_
- `BlockType blockType`
- `CommandSender sender`

#### Methods / Constructors

- **method** `public BlockSetCommand()`
- **method** `void executeWithBlock(@Nonnull CommandContext context, @Nonnull WorldChunk chunk, int x, int y, int z)`  
  _protected_
- **ctor** `sender()`
- **ctor** `setBlock(x, y, z, blockType)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("set", "server.commands.block.set.desc")`

