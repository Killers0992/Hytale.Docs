# server/core/inventory/container/InternalContainerUtilItemStack.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/container/InternalContainerUtilItemStack.java`

## Types

### class `InternalContainerUtilItemStack`

```java
public class InternalContainerUtilItemStack
```

#### Fields

- `short i`
- `short i`
- `short i`
- `short i`
- `short i`
- `short i`
- `short i`
- `short i`
- `short i1`
- `short islot`
- `Item item`
- `Item item`
- `Item item`
- `int itemMaxStack`
- `int itemMaxStack`
- `int itemMaxStack`
- `ItemStack itemStack`
- `ItemStack itemStack`
- `ItemStack itemStack`
- `ItemStack itemStack`
- `ItemStack itemStack1`
- `ItemStack itemStack1`
- `ItemStack newItemStack`
- `int newQuantity`
- `int newQuantity`
- `int newQuantity`
- `int newQuantity`
- `ItemStack newStack`
- `ItemStack newStack`
- `ObjectArrayList<ItemStackSlotTransaction> objectArrayList`
- `ObjectArrayList<ItemStackTransaction> objectArrayList`
- `ObjectArrayList<ItemStackSlotTransaction> objectArrayList`
- `ObjectArrayList<ItemStackSlotTransaction> objectArrayList`
- `ObjectArrayList<ItemStackTransaction> objectArrayList`
- `ObjectArrayList<ItemStackSlotTransaction> objectArrayList1`
- `ItemStack oldItemStack`
- `ItemStack oldItemStack`
- `int quantity`
- `int quantity`
- `int quantity`
- `int quantity`
- `int quantity`
- `int quantity`
- `int quantity`
- `int quantity`
- `int quantityAdjustment`
- `int quantityAdjustment`
- `int quantityAdjustment`
- `int quantityAdjustment`
- `int quantityAdjustment`
- `int quantityAdjustment`
- `int quantityAdjustment`
- `int quantityAdjustment`
- `int quantityAdjustment`
- `int quantityAdjustment`
- `int quantityRemaining`
- `int quantityRemaining`
- `int quantityRemaining`
- `int quantityRemaining`
- `int quantityRemaining`
- `int quantityRemaining`
- `ItemStack remainder`
- `ItemStack remainder`
- `ItemStack remainder`
- `ItemStack remainder`
- `ItemStack remainder`
- `ItemStack remainder`
- `ItemStack remaining`
- `TestRemoveItemSlotResult result`
- `return result`
- `short s`
- `short s`
- `short slot`
- `short slot`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotNew`
- `ItemStack slotNew`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `int testQuantityRemaining`
- `int testQuantityRemaining`
- `int testQuantityRemaining`
- `return testQuantityRemaining`
- `int testQuantityRemaining`
- `int testQuantityRemaining`
- `return testQuantityRemaining`
- `ItemStackSlotTransaction transaction`
- `ItemStackSlotTransaction transaction`
- `ItemStackSlotTransaction transaction`

#### Methods / Constructors

- **ctor** `add(transaction)`
- **ctor** `add(transaction)`
- **ctor** `add(transaction)`
- **ctor** `for(ItemStack itemStack : itemStacks)`
- **ctor** `for(ItemStack itemStack : itemStacks)`
- **ctor** `for(s = 0; s < itemStacks.size()`
- **ctor** `for(i1 = 0; i1 < itemStacks.size()`
- **ctor** `for(i = 0; i < itemStacks.size()`
- **ctor** `for(ItemStack itemStack : itemStacks)`
- **ctor** `for(ItemStack itemStack : itemStacks)`
- **ctor** `for(i = 0; i < itemStacks.size()`
- **ctor** `get(s)`
- **ctor** `getEmptyTransaction(true)`
- **ctor** `getEmptyTransaction(true)`
- **ctor** `getEmptyTransaction(true)`
- **ctor** `getItem()`
- **ctor** `getItem()`
- **ctor** `getItem()`
- **ctor** `getMaxStack()`
- **ctor** `getMaxStack()`
- **ctor** `getMaxStack()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getRemainder()`
- **ctor** `getRemainder()`
- **ctor** `if(quantityAdjustment <= 0)`
- **ctor** `if(newQuantity > 0)`
- **ctor** `if(slotItemStack == null)`
- **ctor** `if(allOrNothing && quantityRemaining > 0)`
- **ctor** `if(quantityAdjustment <= 0)`
- **ctor** `if(slotItemStack == null)`
- **ctor** `if(allOrNothing && quantityRemaining > 0)`
- **ctor** `if(slotItemStack == null)`
- **ctor** `if(allOrNothing && quantityRemaining > 0)`
- **ctor** `if(allOrNothing)`
- **ctor** `if(!fullStacks)`
- **ctor** `if(testQuantityRemaining > 0)`
- **ctor** `if(!fullStacks)`
- **ctor** `if(allOrNothing)`
- **ctor** `if(!fullStacks)`
- **ctor** `if(testQuantityRemaining > 0)`
- **ctor** `if(allOrNothing)`
- **ctor** `if(testQuantityRemaining > 0)`
- **ctor** `if(allOrNothing)`
- **ctor** `if(testQuantityRemaining > 0)`
- **ctor** `if(allOrNothing)`
- **ctor** `if(testQuantityRemaining > 0)`
- **method** `ItemStackTransaction internal_addItemStack(@Nonnull ItemContainer itemContainer, @Nonnull ItemStack itemStack, boolean allOrNothing, boolean fullStacks, boolean filter)`  
  _static_
- **method** `ListTransaction<ItemStackTransaction> internal_addItemStacks(@Nonnull ItemContainer itemContainer, @Nullable List<ItemStack> itemStacks, boolean allOrNothing, boolean fullStacks, boolean filter)`  
  _static_
- **method** `ListTransaction<ItemStackSlotTransaction> internal_addItemStacksOrdered(@Nonnull ItemContainer itemContainer, short offset, @Nullable List<ItemStack> itemStacks, boolean allOrNothing, boolean filter)`  
  _static_
- **method** `ItemStackSlotTransaction internal_addItemStackToSlot(@Nonnull ItemContainer itemContainer, short slot, @Nonnull ItemStack itemStack, boolean allOrNothing, boolean filter)`  
  _static_
- **method** `ItemStackSlotTransaction internal_addToEmptySlot(@Nonnull ItemContainer container, short slot, @Nonnull ItemStack itemStack, int itemMaxStack, boolean filter)`  
  _static_
- **ctor** `internal_addToEmptySlot(itemContainer, i, remaining, itemMaxStack, filter)`
- **method** `ItemStackSlotTransaction internal_addToExistingSlot(@Nonnull ItemContainer container, short slot, @Nonnull ItemStack itemStack, int itemMaxStack, boolean filter)`  
  _static_
- **ctor** `internal_addToExistingSlot(itemContainer, s, remaining, itemMaxStack, filter)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(i)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(i)`
- **ctor** `internal_getSlot(i)`
- **ctor** `internal_getSlot(i)`
- **method** `ItemStackTransaction internal_removeItemStack(@Nonnull ItemContainer itemContainer, @Nonnull ItemStack itemStack, boolean allOrNothing, boolean filter)`  
  _static_
- **method** `SlotTransaction internal_removeItemStackFromSlot(@Nonnull ItemContainer itemContainer, short slot, boolean filter)`  
  _static_
- **method** `ItemStackSlotTransaction internal_removeItemStackFromSlot(@Nonnull ItemContainer itemContainer, short slot, int quantityToRemove, boolean allOrNothing, boolean filter)`  
  _static_
- **method** `ItemStackSlotTransaction internal_removeItemStackFromSlot(@Nonnull ItemContainer itemContainer, short slot, @Nullable ItemStack itemStackToRemove, int quantityToRemove, boolean allOrNothing, boolean filter)`  
  _static_
- **method** `ItemStackSlotTransaction internal_removeItemStackFromSlot(@Nonnull ItemContainer itemContainer, short slot, @Nullable ItemStack itemStackToRemove, int quantityToRemove, boolean allOrNothing, boolean filter, BiPredicate<ItemStack, ItemStack> predicate)`  
  _static_
- **ctor** `internal_removeItemStackFromSlot(itemContainer, i, quantityRemaining, false, filter)`
- **method** `ListTransaction<ItemStackTransaction> internal_removeItemStacks(@Nonnull ItemContainer itemContainer, @Nullable List<ItemStack> itemStacks, boolean allOrNothing, boolean filter)`  
  _static_
- **ctor** `internal_removeSlot(slot)`
- **ctor** `internal_removeSlot(slot)`
- **method** `ItemStackSlotTransaction internal_setItemStackForSlot(@Nonnull ItemContainer itemContainer, short slot, ItemStack itemStack, boolean filter)`  
  _static_
- **ctor** `internal_setSlot(slot, slotNew)`
- **ctor** `internal_setSlot(slot, slotNew)`
- **ctor** `internal_setSlot(slot, itemStack)`
- **ctor** `internal_setSlot(slot, newItemStack)`
- **ctor** `internal_setSlot(slot, itemStack)`
- **ctor** `internal_setSlot(slot, itemStack)`
- **ctor** `internal_setSlot(slot, itemStack)`
- **method** `new ItemStackSlotTransaction(false, ActionType.ADD, slot, slotItemStack, slotItemStack, null, false, false, filter, true, itemStack, itemStack)`
- **method** `new ItemStackSlotTransaction(false, ActionType.ADD, slot, slotItemStack, slotItemStack, null, false, false, filter, true, itemStack, itemStack)`
- **method** `new ItemStackSlotTransaction(false, ActionType.ADD, slot, slotItemStack, slotItemStack, null, false, false, filter, true, itemStack, itemStack)`
- **method** `new ItemStackSlotTransaction(false, ActionType.ADD, slot, slotItemStack, slotItemStack, null, false, false, filter, true, itemStack, itemStack)`
- **method** `new ItemStackSlotTransaction(true, ActionType.ADD, slot, slotItemStack, slotNew, null, false, false, filter, true, itemStack, remainder)`
- **method** `new ItemStackSlotTransaction(false, ActionType.ADD, slot, slotItemStack, slotItemStack, null, false, false, filter, false, itemStack, itemStack)`
- **method** `new ItemStackSlotTransaction(false, ActionType.ADD, slot, slotItemStack, slotItemStack, null, false, false, filter, false, itemStack, itemStack)`
- **method** `new ItemStackSlotTransaction(true, ActionType.ADD, slot, slotItemStack, slotNew, null, false, false, filter, false, itemStack, remainder)`
- **method** `new ItemStackSlotTransaction(false, ActionType.ADD, slot, slotItemStack, slotItemStack, null, allOrNothing, false, filter, false, itemStack, itemStack)`
- **method** `new ItemStackSlotTransaction(true, ActionType.ADD, slot, null, itemStack, null, allOrNothing, false, filter, false, itemStack, null)`
- **method** `new ItemStackSlotTransaction(false, ActionType.ADD, slot, slotItemStack, slotItemStack, null, allOrNothing, false, filter, false, itemStack, itemStack)`
- **method** `new ItemStackSlotTransaction(false, ActionType.ADD, slot, slotItemStack, slotItemStack, null, allOrNothing, false, filter, false, itemStack, itemStack)`
- **method** `new ItemStackSlotTransaction(false, ActionType.ADD, slot, slotItemStack, slotItemStack, null, allOrNothing, false, filter, false, itemStack, itemStack)`
- **method** `new ItemStackSlotTransaction(true, ActionType.ADD, slot, slotItemStack, newItemStack, null, allOrNothing, false, filter, false, itemStack, remainder)`
- **method** `new ItemStackSlotTransaction(false, ActionType.SET, slot, slotItemStack, slotItemStack, null, false, false, filter, false, itemStack, itemStack)`
- **method** `new ItemStackSlotTransaction(true, ActionType.SET, slot, oldItemStack, itemStack, null, false, false, filter, false, itemStack, null)`
- **method** `new ItemStackSlotTransaction(false, ActionType.REMOVE, slot, itemStack, itemStack, null, false, false, filter, false, null, itemStack)`
- **method** `new ItemStackSlotTransaction(false, ActionType.REMOVE, slot, null, null, null, allOrNothing, false, filter, false, null, null)`
- **method** `new ItemStackSlotTransaction(true, ActionType.REMOVE, slot, slotItemStack, itemStack, newStack, allOrNothing, false, filter, false, null, remainder)`
- **method** `new ItemStackSlotTransaction(false, ActionType.REMOVE, slot, itemStack1, itemStack1, null, allOrNothing, false, filter, false, itemStackToRemove, itemStackToRemove)`
- **method** `new ItemStackSlotTransaction(false, ActionType.REMOVE, slot, slotItemStack, slotItemStack, null, allOrNothing, false, filter, false, itemStackToRemove, itemStackToRemove)`
- **method** `new ItemStackSlotTransaction(true, ActionType.REMOVE, slot, null, null, null, allOrNothing, false, filter, false, itemStackToRemove, itemStackToRemove)`
- **method** `new ItemStackSlotTransaction(false, ActionType.REMOVE, slot, slotItemStack, slotItemStack, null, allOrNothing, false, filter, false, itemStackToRemove, itemStackToRemove)`
- **method** `new ItemStackSlotTransaction(true, ActionType.REMOVE, slot, slotItemStack, itemStack, newStack, allOrNothing, false, filter, false, itemStackToRemove, remainder)`
- **ctor** `min(itemMaxStack - quantity, testQuantityRemaining)`
- **ctor** `min(itemMaxStack - quantity, quantityRemaining)`
- **ctor** `min(itemMaxStack, quantityRemaining)`
- **ctor** `min(itemMaxStack, testQuantityRemaining)`
- **ctor** `min(quantity, quantityRemaining)`
- **ctor** `min(quantity, quantityRemaining)`
- **ctor** `min(quantity, testQuantityRemaining)`
- **ctor** `min(quantity, testQuantityRemaining)`
- **ctor** `min(quantity, result.quantityRemaining)`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new SlotTransaction(true, ActionType.REMOVE, slot, oldItemStack, null, oldItemStack, false, false, false)`
- **method** `int testAddToEmptySlots(@Nonnull ItemContainer container, ItemStack itemStack, int itemMaxStack, int testQuantityRemaining, boolean filter)`  
  _static_
- **ctor** `testAddToEmptySlots(itemContainer, itemStack, itemMaxStack, testQuantityRemaining, filter)`
- **ctor** `testAddToEmptySlots(itemContainer, itemStack, itemMaxStack, testQuantityRemaining, filter)`
- **ctor** `testAddToExistingItemStacks(itemContainer, itemStack, itemMaxStack, testQuantityRemaining, filter)`
- **ctor** `testAddToExistingItemStacks(itemContainer, itemStack, itemMaxStack, testQuantityRemaining, filter)`
- **method** `int testAddToExistingItemStacks(@Nonnull ItemContainer container, ItemStack itemStack, int itemMaxStack, int testQuantityRemaining, boolean filter)`  
  _static_
- **method** `int testAddToExistingSlot(@Nonnull ItemContainer abstractItemContainer, short slot, ItemStack itemStack, int itemMaxStack, int testQuantityRemaining, boolean filter)`  
  _static_
- **ctor** `testAddToExistingSlot(itemContainer, slot, itemStack, itemMaxStack, testQuantityRemaining, filter)`
- **ctor** `testAddToExistingSlot(container, i, itemStack, itemMaxStack, testQuantityRemaining, filter)`
- **method** `new TestRemoveItemSlotResult(testQuantityRemaining)`
- **method** `int testRemoveItemStackFromItems(@Nonnull ItemContainer container, ItemStack itemStack, int testQuantityRemaining, boolean filter)`  
  _static_
- **method** `int testRemoveItemStackFromSlot(@Nonnull ItemContainer container, short slot, ItemStack itemStack, int testQuantityRemaining, boolean filter)`  
  _static_
- **method** `int testRemoveItemStackFromSlot(@Nonnull ItemContainer container, short slot, ItemStack itemStack, int testQuantityRemaining, boolean filter, BiPredicate<ItemStack, ItemStack> predicate)`  
  _static_
- **method** `TestRemoveItemSlotResult testRemoveItemStackSlotFromItems(@Nonnull ItemContainer container, ItemStack itemStack, int testQuantityRemaining, boolean filter)`  
  _static_
- **method** `TestRemoveItemSlotResult testRemoveItemStackSlotFromItems(@Nonnull ItemContainer container, ItemStack itemStack, int testQuantityRemaining, boolean filter, BiPredicate<ItemStack, ItemStack> predicate)`  
  _static_
- **ctor** `validateQuantity(quantityToRemove)`
- **ctor** `validateQuantity(quantityToRemove)`
- **ctor** `withQuantity(newQuantity)`
- **ctor** `withQuantity(quantityAdjustment)`
- **ctor** `withQuantity(newQuantity)`
- **ctor** `withQuantity(quantityRemaining)`
- **ctor** `withQuantity(newQuantity)`
- **ctor** `withQuantity(quantityAdjustment)`
- **ctor** `withQuantity(quantityRemaining)`
- **ctor** `withQuantity(newQuantity)`
- **ctor** `withQuantity(quantityAdjustment)`
- **ctor** `withQuantity(quantityRemaining)`

