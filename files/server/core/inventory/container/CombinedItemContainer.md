# server/core/inventory/container/CombinedItemContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/container/CombinedItemContainer.java`

## Types

### class `CombinedItemContainer`

```java
public class CombinedItemContainer extends ItemContainer /* */
```

#### Fields

- `ItemContainer[] arrayOfItemContainer`
- `byte b`
- `boolean cantMoveToSlot`
- `short capacity`
- `short capacity`
- `short capacity`
- `short capacity`
- `short capacity`
- `short capacity`
- `short capacity`
- `short capacity`
- `return capacity`
- `short capacity`
- `short capacity`
- `< capacity`
- `short capacity`
- `ClearTransaction clear`
- `return container`
- `ItemContainer container`
- `ItemContainer container`
- `EventRegistration[] containerRegistrations`
- `ItemContainer[] containers`  
  _final_
- `Transaction containerTransaction`
- `return false`
- `return false`
- `return false`
- `return false`
- `short finalStart`
- `int i`
- `int i`
- `short i`
- `ItemStack[] items`
- `ItemStack itemStack`
- `ItemStack[] itemStacks`
- `return null`
- `return null`
- `return null`
- `return null`
- `int result`
- `return result`
- `short slot`
- `short start`
- `short start`
- `short start`
- `CombinedItemContainer that`
- `EventRegistration thisRegistration`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `apply(x)`
- **ctor** `apply(x)`
- **ctor** `booleanValue()`
- **method** `boolean cantAddToSlot(short slot, ItemStack itemStack, ItemStack slotItemStack)`  
  _protected_
- **ctor** `cantAddToSlot(slot, itemStack, slotItemStack)`
- **method** `boolean cantDropFromSlot(short slot)`  
  _protected_
- **ctor** `cantDropFromSlot(slot)`
- **method** `boolean cantMoveToSlot(ItemContainer fromContainer, short slotFrom)`  
  _protected_
- **ctor** `cantMoveToSlot(fromContainer, slotFrom)`
- **method** `boolean cantRemoveFromSlot(short slot)`  
  _protected_
- **ctor** `cantRemoveFromSlot(slot)`
- **method** `CombinedItemContainer clone()`  
  _public_
- **ctor** `combine(thisRegistration, containerRegistrations)`
- **method** `public CombinedItemContainer(ItemContainer... containers)`
- **method** `boolean containsContainer(ItemContainer itemContainer)`  
  _public_
- **method** `boolean equals(Object o)`  
  _public_
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `for(int i = 0; i < this.containers.length; i++)`
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `for(ItemContainer container : this.containers)`
- **ctor** `fromParent(this, start, container)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `getCapacity()`
- **ctor** `getCapacity()`
- **ctor** `getCapacity()`
- **ctor** `getCapacity()`
- **ctor** `getCapacity()`
- **ctor** `getCapacity()`
- **ctor** `getCapacity()`
- **method** `short getCapacity()`  
  _public_
- **ctor** `getCapacity()`
- **ctor** `getCapacity()`
- **ctor** `getCapacity()`
- **method** `ItemContainer getContainer(int index)`  
  _public_
- **method** `ItemContainer getContainerForSlot(short slot)`  
  _public_
- **method** `int getContainersSize()`  
  _public_
- **ctor** `getItems()`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(slot >= capacity)`
- **ctor** `if(slot >= capacity)`
- **ctor** `if(slot >= capacity)`
- **ctor** `if(slot >= capacity)`
- **ctor** `if(slot >= capacity)`
- **ctor** `if(slot >= capacity)`
- **ctor** `if(slot >= capacity)`
- **ctor** `if(b < i)`
- **ctor** `if(o instanceof CombinedItemContainer)`
- **ctor** `if(slot >= capacity)`
- **method** `ClearTransaction internal_clear()`  
  _protected_
- **ctor** `internal_clear()`
- **method** `ItemStack internal_getSlot(short slot)`  
  _protected_
- **ctor** `internal_getSlot(slot)`
- **ctor** `internal_getSlot(i)`
- **method** `return internal_removeSlot(slot)`
- **method** `ItemStack internal_removeSlot(short slot)`  
  _protected_
- **ctor** `internal_removeSlot(slot)`
- **method** `ItemStack internal_setSlot(short slot, ItemStack itemStack)`  
  _protected_
- **ctor** `internal_setSlot(slot, itemStack)`
- **ctor** `intValue()`
- **method** `V readAction(@Nonnull Supplier<V> action)`
- **method** `V readAction(@Nonnull Function<X, V> action, X x)`
- **method** `return readAction0(0, action)`
- **method** `V readAction0(int i, @Nonnull Supplier<V> action)`
- **method** `return readAction0(0, action, x)`
- **method** `V readAction0(int i, @Nonnull Function<X, V> action, X x)`
- **method** `EventRegistration registerChangeEvent(short priority, @Nonnull Consumer<ItemContainer.ItemContainerChangeEvent> consumer)`  
  _public_
- **ctor** `registerChangeEvent(priority, consumer)`
- **method** `void sendUpdate(@Nonnull Transaction transaction)`  
  _protected_
- **ctor** `sendUpdate(transaction)`
- **ctor** `sendUpdate(containerTransaction)`
- **method** `void setGlobalFilter(FilterType globalFilter)`  
  _public_
- **method** `void setSlotFilter(FilterActionType actionType, short slot, SlotFilter filter)`  
  _public_
- **ctor** `setSlotFilter(actionType, slot, filter)`
- **ctor** `valueOf(hash)`
- **ctor** `while(true)`
- **method** `V writeAction(@Nonnull Supplier<V> action)`
- **method** `V writeAction(@Nonnull Function<X, V> action, X x)`
- **method** `return writeAction0(0, action)`
- **method** `V writeAction0(int i, @Nonnull Supplier<V> action)`
- **method** `return writeAction0(0, action, x)`
- **method** `V writeAction0(int i, @Nonnull Function<X, V> action, X x)`

