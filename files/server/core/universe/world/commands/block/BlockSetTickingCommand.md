# server/core/universe/world/commands/block/BlockSetTickingCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/BlockSetTickingCommand.java`

## Types

### class `BlockSetTickingCommand`

```java
public class BlockSetTickingCommand extends SimpleBlockCommand
```

#### Fields

- `CommandSender sender`

#### Methods / Constructors

- **method** `public BlockSetTickingCommand()`
- **method** `void executeWithBlock(@Nonnull CommandContext context, @Nonnull WorldChunk chunk, int x, int y, int z)`  
  _protected_
- **ctor** `sender()`
- **ctor** `setPermissionGroup(null)`
- **ctor** `setTicking(x, y, z, true)`
- **ctor** `super("setticking", "server.commands.block.setticking.desc")`

