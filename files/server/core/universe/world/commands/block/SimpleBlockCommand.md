# server/core/universe/world/commands/block/SimpleBlockCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/SimpleBlockCommand.java`

## Types

### class `SimpleBlockCommand`

```java
abstract class SimpleBlockCommand extends AbstractWorldCommand
```

#### Fields

- `Vector3i blockPos`
- `long chunkIndex`
- `RelativeIntPosition coords`
- `RequiredArg<RelativeIntPosition> coordsArg`  
  _final_
- `Message MESSAGE_COMMANDS_ERROR_EXCEPTION`  
  _final_
- `return null`
- `CommandSender sender`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void executeWithBlock(@Nonnull CommandContext paramCommandContext, @Nonnull WorldChunk paramWorldChunk, int paramInt1, int paramInt2, int paramInt3)`  
  _abstract_
- **ctor** `indexChunkFromBlock(x, z)`
- **ctor** `log("Error getting chunk for command")`
- **ctor** `sender()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERROR_EXCEPTION)`
- **method** `public SimpleBlockCommand(@Nonnull String name, @Nonnull String description)`
- **ctor** `super(name, description)`
- **ctor** `translation("server.commands.error.exception")`
- **ctor** `withRequiredArg("x y z", "server.commands.block.set.arg.coords", ArgTypes.RELATIVE_BLOCK_POSITION)`

