# server/core/command/commands/player/inventory/InventorySeeCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/inventory/InventorySeeCommand.java`

## Types

### class `InventorySeeCommand`

```java
public class InventorySeeCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `CombinedItemContainer combinedItemContainer1`
- `DelegateItemContainer<CombinedItemContainer> delegateItemContainer`
- `DelegateItemContainer<CombinedItemContainer> delegateItemContainer1`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Player playerComponent`
- `CombinedItemContainer targetInventory`
- `RequiredArg<PlayerRef> targetPlayerArg`  
  _final_
- `Player targetPlayerComponent`
- `PlayerRef targetPlayerRef`
- `Ref<EntityStore> targetRef`
- `Store<EntityStore> targetStore`
- `World targetWorld`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getCombinedHotbarFirst()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(targetPlayerComponent == null)`
- **method** `public InventorySeeCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `setGlobalFilter(FilterType.DENY_ALL)`
- **ctor** `super("see", "server.commands.inventorysee.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`

