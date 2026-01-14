# builtin/adventure/objectives/completion/GiveItemsCompletion.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/completion/GiveItemsCompletion.java`

## Types

### class `GiveItemsCompletion`

```java
public class GiveItemsCompletion extends ObjectiveCompletion
```

#### Fields

- `Entity entity`
- `Inventory inventory`
- `Message itemNameMessage`
- `List<ItemStack> itemStacks`
- `LivingEntity livingEntity`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `boolean showItemNotification`
- `Store<EntityStore> store`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `World world`

#### Methods / Constructors

- **ctor** `for(ItemStack itemStack : itemStacks)`
- **method** `GiveItemsCompletionAsset getAsset()`  
  _public_
- **ctor** `getAsset()`
- **ctor** `getEntity(participantReference, componentAccessor)`
- **ctor** `getInventory()`
- **ctor** `getShowItemPickupNotifications()`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **method** `public GiveItemsCompletion(@Nonnull GiveItemsCompletionAsset asset)`
- **method** `void handle(@Nonnull Objective objective, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(playerComponent != null)`
- **ctor** `if(showItemNotification)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

