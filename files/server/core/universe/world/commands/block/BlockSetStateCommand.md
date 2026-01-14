# server/core/universe/world/commands/block/BlockSetStateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/BlockSetStateCommand.java`

## Types

### class `BlockSetStateCommand`

```java
public class BlockSetStateCommand extends SimpleBlockCommand
```

#### Fields

- `int blockId`
- `BlockType blockType`
- `String state`
- `RequiredArg<String> stateArg`  
  _final_

#### Methods / Constructors

- **method** `public BlockSetStateCommand()`
- **method** `void executeWithBlock(@Nonnull CommandContext context, @Nonnull WorldChunk chunk, int x, int y, int z)`  
  _protected_
- **ctor** `getAsset(blockId)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `setBlockInteractionState(x, y, z, blockType, state, true)`
- **ctor** `super("setstate", "")`

