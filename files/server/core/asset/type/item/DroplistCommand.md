# server/core/asset/type/item/DroplistCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/DroplistCommand.java`

## Types

### class `DroplistCommand`

```java
public class DroplistCommand extends CommandBase
```

#### Fields

- `Integer> accumulatedDrops`
- `int count`
- `< count`
- `OptionalArg<Integer> countArg`  
  _final_
- `String droplistId`
- `int i`
- `ItemDropList itemDropList`
- `RequiredArg<String> itemDroplistArg`  
  _final_
- `Message message`
- `List<ItemStack> randomItemsToDrop`

#### Methods / Constructors

- **method** `public DroplistCommand()`
- **method** `void executeSync(@NonNullDecl CommandContext context)`  
  _protected_
- **ctor** `for(int i = 0; i < count; i++)`
- **ctor** `for(ItemStack itemStack : randomItemsToDrop)`
- **ctor** `get(context)`
- **ctor** `getAsset(droplistId)`
- **ctor** `getRandomItemDrops(droplistId)`
- **ctor** `if(itemDropList == null)`
- **ctor** `sendMessage(message)`
- **ctor** `super("droplist", "server.commands.droplist.desc")`

