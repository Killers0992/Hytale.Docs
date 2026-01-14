# server/core/inventory/container/InternalContainerUtilResource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/container/InternalContainerUtilResource.java`

## Types

### class `InternalContainerUtilResource`

```java
public class InternalContainerUtilResource
```

#### Fields

- `ResourceQuantity clone`
- `int consumed`
- `int diff`
- `short i`
- `short i`
- `short i`
- `ItemStack itemStack`
- `int newItemStackQuantity`
- `ItemStack newStack`
- `int newValue`
- `ObjectArrayList<ResourceSlotTransaction> objectArrayList`
- `ObjectArrayList<ResourceTransaction> objectArrayList`
- `int quantityAdjustment`
- `int quantityAdjustment`
- `int quantityInItems`
- `int quantityInItems`
- `int quantityInItemsAdjustment`
- `int quantityInItemsAdjustment`
- `int quantityInItemsRemaining`
- `int quantityInItemsRemaining`
- `int quantityRemaining`
- `int quantityRemaining`
- `ItemResourceType resourceType`
- `ItemResourceType resourceType`
- `int resourceTypeQuantity`
- `int resourceTypeQuantity`
- `TestRemoveItemSlotResult result`
- `return result`
- `Item slotItem`
- `Item slotItem`
- `ItemStack slotItemStack`
- `ItemStack slotItemStack`
- `ItemStack slotNewItemStack`
- `int testQuantityRemaining`
- `int testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `return testQuantityRemaining`
- `ResourceSlotTransaction transaction`

#### Methods / Constructors

- **ctor** `add(transaction)`
- **ctor** `ceil(quantityRemaining / resourceTypeQuantity)`
- **ctor** `ceil(testQuantityRemaining / resourceTypeQuantity)`
- **ctor** `clone(quantityRemaining)`
- **ctor** `for(ResourceQuantity resource : resources)`
- **ctor** `for(ResourceQuantity resource : resources)`
- **ctor** `getConsumed()`
- **ctor** `getEmptyTransaction(true)`
- **ctor** `getItem()`
- **ctor** `getItem()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getQuantity()`
- **ctor** `getRemainder()`
- **ctor** `getResourceType(slotItem)`
- **ctor** `getResourceType(slotItem)`
- **ctor** `if(slotItemStack == null)`
- **ctor** `if(resourceType == null)`
- **ctor** `if(allOrNothing && quantityRemaining > 0)`
- **ctor** `if(quantityAdjustment <= 0)`
- **ctor** `if(allOrNothing || exactAmount)`
- **ctor** `if(testQuantityRemaining > 0)`
- **ctor** `if(exactAmount && testQuantityRemaining < 0)`
- **ctor** `if(allOrNothing || exactAmount)`
- **ctor** `if(testQuantityRemaining > 0)`
- **ctor** `if(exactAmount && testQuantityRemaining < 0)`
- **ctor** `if(newValue != result.quantityRemaining)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(slot)`
- **method** `ResourceTransaction internal_removeResource(@Nonnull ItemContainer itemContainer, @Nonnull ResourceQuantity resource, boolean allOrNothing, boolean exactAmount, boolean filter)`  
  _static_
- **method** `ResourceSlotTransaction internal_removeResourceFromSlot(@Nonnull ItemContainer itemContainer, short slot, @Nonnull ResourceQuantity resource, boolean allOrNothing, boolean filter)`  
  _static_
- **ctor** `internal_removeResourceFromSlot(itemContainer, i, clone, false, filter)`
- **method** `ListTransaction<ResourceTransaction> internal_removeResources(@Nonnull ItemContainer itemContainer, @Nullable List<ResourceQuantity> resources, boolean allOrNothing, boolean exactAmount, boolean filter)`  
  _static_
- **ctor** `internal_setSlot(slot, slotNewItemStack)`
- **ctor** `max(quantityInItems - quantityInItemsAdjustment, 0)`
- **ctor** `min(quantityInItems, quantityInItemsRemaining)`
- **ctor** `min(quantityInItems, quantityInItemsRemaining)`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ResourceSlotTransaction(true, ActionType.REMOVE, slot, slotItemStack, slotNewItemStack, newStack, allOrNothing, false, filter, resource, quantityRemaining, quantityAdjustment)`
- **method** `new TestRemoveItemSlotResult(testQuantityRemaining)`
- **method** `int testRemoveResourceFromItems(@Nonnull ItemContainer container, @Nonnull ResourceQuantity resource, int testQuantityRemaining, boolean filter)`  
  _static_
- **ctor** `testRemoveResourceFromSlot(container, i, resource, testQuantityRemaining, filter)`
- **ctor** `testRemoveResourceFromSlot(container, i, resource, result.quantityRemaining, filter)`
- **method** `int testRemoveResourceFromSlot(@Nonnull ItemContainer container, short slot, @Nonnull ResourceQuantity resource, int testQuantityRemaining, boolean filter)`  
  _static_
- **method** `TestRemoveItemSlotResult testRemoveResourceSlotFromItems(@Nonnull ItemContainer container, @Nonnull ResourceQuantity resource, int testQuantityRemaining, boolean filter)`  
  _static_
- **ctor** `withQuantity(newItemStackQuantity)`
- **ctor** `withQuantity(quantityInItemsAdjustment)`

