# server/core/modules/blockset/commands/BlockSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/blockset/commands/BlockSetCommand.java`

## Types

### class `BlockSetCommand`

```java
public class BlockSetCommand extends CommandBase /* */
```

#### Fields

- `OptionalArg<String> blockSetArg`  
  _final_
- `Set<Message> blockSetKeys`
- `BlockSetModule blockSetModule`  
  _final_
- `String blockSetName`
- `int index`
- `ObjectArrayList objectArrayList`
- `IntSet set`

#### Methods / Constructors

- **method** `public BlockSetCommand(@Nonnull BlockSetModule blockSetModule)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(index)`
- **ctor** `getIndex(blockSetName)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `if(set == null)`
- **method** `new ObjectArrayList()`
- **ctor** `sort(null)`
- **ctor** `super("blockset", "server.commands.blockset.desc")`

