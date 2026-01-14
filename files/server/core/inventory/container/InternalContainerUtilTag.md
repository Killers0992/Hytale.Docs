# server/core/inventory/container/InternalContainerUtilTag.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/container/InternalContainerUtilTag.java`

## Types

### class `InternalContainerUtilTag`

```java
public class InternalContainerUtilTag
```

#### Fields

- `short i`
- `short i`
- `short i`
- `ItemStack itemStack`
- `int newItemStackQuantity`
- `ItemStack newStack`
- `ObjectArrayList<TagSlotTransaction> objectArrayList`
- `int quantityInItems`
- `int quantityInItems`
- `int quantityInItems`
- `int quantityInItems`
- `int quantityInItemsAdjustment`
- `int quantityInItemsRemaining`
- `int quantityRemaining`
- `int quantityRemaining`
- `TestRemoveItemSlotResult result`
- `return result`
- `Item slotItem`
- `Item slotItem`
- `AssetExtraInfo.Data slotItemData`
- `AssetExtraInfo.Data slotItemData`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotNewItemStack`
- `int testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `TagSlotTransaction transaction`

#### Methods / Constructors

- **ctor** `add(transaction)`
- **ctor** `getData()`
- **ctor** `getData()`
- **ctor** `getItem()`
- **ctor** `getItem()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getRemainder()`
- **ctor** `if(slotItemStack == null)`
- **ctor** `if(allOrNothing && quantityRemaining > 0)`
- **ctor** `if(allOrNothing || exactAmount)`
- **ctor** `if(testQuantityRemaining > 0)`
- **ctor** `if(exactAmount && testQuantityRemaining < 0)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(i)`
- **ctor** `internal_getSlot(i)`
- **ctor** `internal_getSlot(slot)`
- **method** `TagTransaction internal_removeTag(@Nonnull ItemContainer itemContainer, int tagIndex, int quantity, boolean allOrNothing, boolean exactAmount, boolean filter)`  
  _static_
- **method** `TagSlotTransaction internal_removeTagFromSlot(@Nonnull ItemContainer itemContainer, short slot, int tagIndex, int quantity, boolean allOrNothing, boolean filter)`  
  _static_
- **ctor** `internal_removeTagFromSlot(itemContainer, i, tagIndex, quantityRemaining, allOrNothing, filter)`
- **ctor** `internal_setSlot(slot, slotNewItemStack)`
- **ctor** `min(quantityInItems, quantityInItemsRemaining)`
- **ctor** `min(quantityInItems, testQuantityRemaining)`
- **ctor** `min(quantityInItems, result.quantityRemaining)`
- **ctor** `min(quantityInItems, testQuantityRemaining)`
- **method** `new ObjectArrayList()`
- **method** `new TagSlotTransaction(false, ActionType.REMOVE, slot, itemStack, itemStack, null, allOrNothing, false, filter, tagIndex, quantity)`
- **method** `new TagSlotTransaction(false, ActionType.REMOVE, slot, null, null, null, allOrNothing, false, filter, tagIndex, quantity)`
- **method** `new TagSlotTransaction(false, ActionType.REMOVE, slot, slotItemStack, slotItemStack, null, allOrNothing, false, filter, tagIndex, quantity)`
- **method** `new TagSlotTransaction(false, ActionType.REMOVE, slot, slotItemStack, slotItemStack, null, allOrNothing, false, filter, tagIndex, quantity)`
- **method** `new TagSlotTransaction(true, ActionType.REMOVE, slot, slotItemStack, slotNewItemStack, newStack, allOrNothing, false, filter, tagIndex, quantityRemaining)`
- **method** `new TestRemoveItemSlotResult(testQuantityRemaining)`
- **ctor** `testRemoveTagFromItems(itemContainer, tagIndex, quantity, filter)`
- **method** `int testRemoveTagFromItems(@Nonnull ItemContainer container, int tagIndex, int testQuantityRemaining, boolean filter)`  
  _static_
- **method** `int testRemoveTagFromSlot(@Nonnull ItemContainer container, short slot, int tagIndex, int testQuantityRemaining, boolean filter)`  
  _static_
- **method** `TestRemoveItemSlotResult testRemoveTagSlotFromItems(@Nonnull ItemContainer container, int tagIndex, int testQuantityRemaining, boolean filter)`  
  _static_
- **ctor** `validateQuantity(quantity)`
- **ctor** `withQuantity(newItemStackQuantity)`
- **ctor** `withQuantity(quantityInItemsAdjustment)`

