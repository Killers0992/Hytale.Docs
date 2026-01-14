# server/core/command/commands/player/inventory/InventoryClearCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/inventory/InventoryClearCommand.java`

## Types

### class `InventoryClearCommand`

```java
public class InventoryClearCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_CLEARINV_SUCCESS`  
  _final_
- `Player playerComponent`

#### Methods / Constructors

- **ctor** `clear()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public InventoryClearCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CLEARINV_SUCCESS)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("clear", "server.commands.inventoryclear.desc")`
- **ctor** `translation("server.commands.clearinv.success")`

