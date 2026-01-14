# server/core/entity/entities/player/pages/itemrepair/RepairItemInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/pages/itemrepair/RepairItemInteraction.java`

## Types

### class `RepairItemInteraction`

```java
public class RepairItemInteraction extends ChoiceInteraction
```

#### Fields

- `ItemContainer heldItemContainer`
- `ItemContext heldItemContext`  
  _final_
- `short heldItemSlot`
- `ItemStack heldItemStack`
- `ItemContext itemContext`  
  _final_
- `ItemStack itemStack`
- `double itemStackDurability`
- `double itemStackMaxDurability`
- `ItemStack newItemStack`
- `Message newItemStackMessage`
- `double newMaxDurability`
- `PageManager pageManager`
- `Player playerComponent`
- `double ratioAmountRepaired`
- `double repairPenalty`  
  _final_
- `ItemStackSlotTransaction replaceTransaction`
- `ItemStackSlotTransaction slotTransaction`

#### Methods / Constructors

- **ctor** `getContainer()`
- **ctor** `getDurability()`
- **ctor** `getItemStack()`
- **ctor** `getItemStack()`
- **ctor** `getMaxDurability()`
- **ctor** `getPageManager()`
- **ctor** `getSlot()`
- **ctor** `if(itemStackDurability >= newMaxDurability)`
- **ctor** `if(newMaxDurability <= 10.0D)`
- **ctor** `removeItemStackFromSlot(heldItemSlot, heldItemStack, 1)`
- **method** `public RepairItemInteraction(ItemContext itemContext, double repairPenalty, ItemContext heldItemContext)`
- **method** `void run(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef)`  
  _public_
- **ctor** `setPage(ref, store, Page.None)`
- **ctor** `setPage(ref, store, Page.None)`
- **ctor** `setPage(ref, store, Page.None)`
- **ctor** `setPage(ref, store, Page.None)`
- **ctor** `withRestoredDurability(newMaxDurability)`

