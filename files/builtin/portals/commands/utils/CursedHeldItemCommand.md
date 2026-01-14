# builtin/portals/commands/utils/CursedHeldItemCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/commands/utils/CursedHeldItemCommand.java`

## Types

### class `CursedHeldItemCommand`

```java
public class CursedHeldItemCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `AdventureMetadata adventureMeta`
- `ItemStack edited`
- `ItemStack inHandItemStack`
- `Inventory inventory`
- `Message MESSAGE_COMMANDS_CURSE_THIS_NOT_HOLDING_ITEM`  
  _final_
- `Player playerComponent`

#### Methods / Constructors

- **method** `public CursedHeldItemCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getActiveHotbarItem()`
- **ctor** `getFromMetadataOrDefault("Adventure", AdventureMetadata.CODEC)`
- **ctor** `getInventory()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CURSE_THIS_NOT_HOLDING_ITEM)`
- **ctor** `super("cursethis", "server.commands.cursethis.desc")`
- **ctor** `translation("server.commands.cursethis.notHoldingItem")`
- **ctor** `withMetadata(AdventureMetadata.KEYED_CODEC, adventureMeta)`

