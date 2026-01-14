# server/core/command/commands/player/inventory/ItemStateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/inventory/ItemStateCommand.java`

## Types

### class `ItemStateCommand`

```java
public class ItemStateCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `byte activeHotbarSlot`
- `ItemContainer hotbar`
- `Inventory inventory`
- `ItemStack item`
- `Message MESSAGE_COMMANDS_ITEMSTATE_NO_ITEM`  
  _final_
- `Player playerComponent`
- `String state`
- `RequiredArg<String> stateArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getActiveHotbarSlot()`
- **ctor** `getHotbar()`
- **ctor** `getInventory()`
- **ctor** `if(activeHotbarSlot == -1)`
- **ctor** `if(item == null)`
- **method** `public ItemStateCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ITEMSTATE_NO_ITEM)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ITEMSTATE_NO_ITEM)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("itemstate", "server.commands.itemstate.desc")`
- **ctor** `translation("server.commands.itemstate.noItem")`

