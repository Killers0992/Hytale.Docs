# server/core/inventory/container/InternalContainerUtilMaterial.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/container/InternalContainerUtilMaterial.java`

## Types

### class `InternalContainerUtilMaterial`

```java
public class InternalContainerUtilMaterial
```

#### Fields

- `MaterialQuantity clone`
- `short i`
- `short i`
- `short i1`
- `short i1`
- `short islot`
- `short islot`
- `MaterialQuantity material`
- `MaterialQuantity material`
- `ObjectArrayList<MaterialSlotTransaction> objectArrayList`
- `ObjectArrayList<MaterialTransaction> objectArrayList`
- `ObjectArrayList<MaterialSlotTransaction> objectArrayList`
- `ObjectArrayList<MaterialSlotTransaction> objectArrayList1`
- `ObjectArrayList<MaterialSlotTransaction> objectArrayList1`
- `int quantityRemaining`
- `ResourceSlotTransaction resourceTransaction`
- `short s`
- `short slot`
- `short slot`
- `ItemStackSlotTransaction slotTransaction`
- `TagSlotTransaction tagTransaction`
- `int testQuantityRemaining`
- `int testQuantityRemaining`
- `int testQuantityRemaining`
- `MaterialSlotTransaction transaction`

#### Methods / Constructors

- **ctor** `add(transaction)`
- **ctor** `clone(quantityRemaining)`
- **ctor** `for(MaterialQuantity material : materials)`
- **ctor** `for(MaterialQuantity material : materials)`
- **ctor** `for(s = 0; s < materials.size()`
- **ctor** `for(i1 = 0; i1 < materials.size()`
- **ctor** `for(i1 = 0; i1 < materials.size()`
- **ctor** `for(i = 0; i < materials.size()`
- **ctor** `get(s)`
- **ctor** `get(i)`
- **ctor** `getEmptyTransaction(true)`
- **ctor** `getEmptyTransaction(true)`
- **ctor** `getEmptyTransaction(false)`
- **ctor** `getQuantity()`
- **ctor** `getRemainder()`
- **method** `TestRemoveItemSlotResult getTestRemoveMaterialFromItems(@Nonnull ItemContainer container, @Nonnull MaterialQuantity material, int testQuantityRemaining, boolean filter)`  
  _static_
- **ctor** `if(allOrNothing || exactAmount)`
- **ctor** `if(testQuantityRemaining > 0)`
- **ctor** `if(exactAmount && testQuantityRemaining < 0)`
- **ctor** `if(allOrNothing || exactAmount)`
- **ctor** `if(testQuantityRemaining > 0)`
- **ctor** `if(exactAmount && testQuantityRemaining < 0)`
- **ctor** `if(allOrNothing || exactAmount)`
- **ctor** `if(testQuantityRemaining > 0)`
- **ctor** `if(exactAmount && testQuantityRemaining < 0)`
- **method** `MaterialTransaction internal_removeMaterial(@Nonnull ItemContainer itemContainer, @Nonnull MaterialQuantity material, boolean allOrNothing, boolean exactAmount, boolean filter)`  
  _static_
- **method** `MaterialSlotTransaction internal_removeMaterialFromSlot(@Nonnull ItemContainer itemContainer, short slot, @Nonnull MaterialQuantity material, boolean allOrNothing, boolean filter)`  
  _static_
- **ctor** `internal_removeMaterialFromSlot(itemContainer, i, clone, false, filter)`
- **method** `ListTransaction<MaterialTransaction> internal_removeMaterials(@Nonnull ItemContainer itemContainer, @Nullable List<MaterialQuantity> materials, boolean allOrNothing, boolean exactAmount, boolean filter)`  
  _static_
- **method** `ListTransaction<MaterialSlotTransaction> internal_removeMaterialsOrdered(@Nonnull ItemContainer itemContainer, short offset, @Nullable List<MaterialQuantity> materials, boolean allOrNothing, boolean exactAmount, boolean filter)`  
  _static_
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `int testRemoveMaterialFromItems(@Nonnull ItemContainer container, @Nonnull MaterialQuantity material, int testQuantityRemaining, boolean filter)`  
  _static_
- **method** `int testRemoveMaterialFromSlot(@Nonnull ItemContainer container, short slot, @Nonnull MaterialQuantity material, int testQuantityRemaining, boolean filter)`  
  _static_

