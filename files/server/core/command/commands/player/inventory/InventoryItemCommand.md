# server/core/command/commands/player/inventory/InventoryItemCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/inventory/InventoryItemCommand.java`

## Types

### class `InventoryItemCommand`

```java
public class InventoryItemCommand extends AbstractPlayerCommand
```

#### Fields

- `ItemStack activeHotbarItem`
- `byte activeHotbarSlot`
- `ItemStackItemContainer backpackInventory`
- `ItemContainer hotbar`
- `Inventory inventory`
- `Message MESSAGE_COMMANDS_INVENTORY_ITEM_NO_CONTAINER_ON_ITEM`  
  _final_
- `Message MESSAGE_COMMANDS_INVENTORY_ITEM_NO_ITEM_IN_HAND`  
  _final_
- `Player playerComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getActiveHotbarItem()`
- **ctor** `getActiveHotbarSlot()`
- **ctor** `getHotbar()`
- **ctor** `getInventory()`
- **method** `public InventoryItemCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_INVENTORY_ITEM_NO_ITEM_IN_HAND)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_INVENTORY_ITEM_NO_CONTAINER_ON_ITEM)`
- **ctor** `super("item", "server.commands.inventoryitem.desc")`
- **ctor** `translation("server.commands.inventory.item.noItemInHand")`
- **ctor** `translation("server.commands.inventory.item.noContainerOnItem")`

