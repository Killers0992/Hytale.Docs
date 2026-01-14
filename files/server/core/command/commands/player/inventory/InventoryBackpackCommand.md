# server/core/command/commands/player/inventory/InventoryBackpackCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/inventory/InventoryBackpackCommand.java`

## Types

### class `InventoryBackpackCommand`

```java
public class InventoryBackpackCommand extends AbstractPlayerCommand
```

#### Fields

- `short capacity`
- `Inventory inventory`
- `ItemStack item`
- `Message MESSAGE_COMMANDS_INVENTORY_BACKPACK_RESIZED`  
  _final_
- `Message MESSAGE_COMMANDS_INVENTORY_BACKPACK_SIZE`  
  _final_
- `ObjectListIterator<ItemStack> objectListIterator`
- `Player playerComponent`
- `ObjectArrayList<ItemStack> remainder`
- `OptionalArg<Integer> sizeArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(ObjectListIterator<ItemStack> objectListIterator = remainder.iterator()`
- **ctor** `getInventory()`
- **ctor** `hasNext()`
- **method** `public InventoryBackpackCommand()`
- **ctor** `next()`
- **method** `new ObjectArrayList()`
- **ctor** `shortValue()`
- **ctor** `super("backpack", "server.commands.inventorybackpack.desc")`
- **ctor** `translation("server.commands.inventory.backpack.size")`
- **ctor** `translation("server.commands.inventory.backpack.resized")`

