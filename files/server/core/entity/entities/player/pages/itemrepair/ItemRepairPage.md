# server/core/entity/entities/player/pages/itemrepair/ItemRepairPage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/pages/itemrepair/ItemRepairPage.java`

## Types

### class `ItemRepairPage`

```java
public class ItemRepairPage extends ChoiceBasePage /* */
```

#### Fields

- `ItemContext itemContext`
- `ItemStack itemStack`
- `ObjectArrayList<ItemRepairElement> objectArrayList`
- `short slot`

#### Methods / Constructors

- **ctor** `appendInline("#ElementList", "Label { Text: %customUI.itemRepairPage.noItems; Style: (Alignment: Center)`
- **method** `void build(@Nonnull Ref<EntityStore> ref, @Nonnull UICommandBuilder commandBuilder, @Nonnull UIEventBuilder eventBuilder, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `build(ref, commandBuilder, eventBuilder, store)`
- **ctor** `clear("#ElementList")`
- **ctor** `for(slot = 0; slot < itemContainer.getCapacity()`
- **method** `ChoiceElement[] getItemElements(@Nonnull ItemContainer itemContainer, double repairPenalty, ItemContext heldItemContext)`  
  _static_
- **ctor** `getItemStack(slot)`
- **method** `new ItemContext(itemContainer, slot, itemStack)`
- **method** `public ItemRepairPage(@Nonnull PlayerRef playerRef, @Nonnull ItemContainer itemContainer, double repairPenalty, ItemContext heldItemContext)`
- **method** `new ObjectArrayList()`
- **ctor** `toArray(x$0 -> new ChoiceElement[x$0])`

