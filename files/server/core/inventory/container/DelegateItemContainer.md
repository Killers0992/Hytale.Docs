# server/core/inventory/container/DelegateItemContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/container/DelegateItemContainer.java`

## Types

### class `DelegateItemContainer`

```java
public class DelegateItemContainer extends ItemContainer> /* */ extends ItemContainer /* */
```

#### Fields

- `T delegate`  
  _private_
- `EventRegistration[] delegateRegistration`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `SlotFilter filter`
- `FilterType globalFilter`  
  _private_
- `Int2ObjectConcurrentHashMap<SlotFilter> map`
- `int result`
- `return result`
- `Int2ObjectConcurrentHashMap<SlotFilter>> slotFilters`
- `DelegateItemContainer<?> that`
- `EventRegistration thisRegistration`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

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
- **method** `ClearTransaction clear()`  
  _public_
- **ctor** `clear()`
- **method** `DelegateItemContainer<T> clone()`  
  _public_
- **ctor** `combine(thisRegistration, delegateRegistration)`
- **method** `public DelegateItemContainer(T delegate)`
- **method** `new DelegateItemContainer(this.delegate)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `get(actionType)`
- **ctor** `get(slot)`
- **method** `short getCapacity()`  
  _public_
- **ctor** `getCapacity()`
- **method** `T getDelegate()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(filter != null)`
- **method** `ClearTransaction internal_clear()`  
  _protected_
- **ctor** `internal_clear()`
- **method** `ItemStack internal_getSlot(short slot)`  
  _protected_
- **ctor** `internal_getSlot(slot)`
- **method** `ItemStack internal_removeSlot(short slot)`  
  _protected_
- **ctor** `internal_removeSlot(slot)`
- **method** `ItemStack internal_setSlot(short slot, ItemStack itemStack)`  
  _protected_
- **ctor** `internal_setSlot(slot, itemStack)`
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **ctor** `put(slot, filter)`
- **method** `V readAction(Supplier<V> action)`
- **ctor** `readAction(action)`
- **method** `V readAction(Function<X, V> action, X x)`
- **ctor** `readAction(action, x)`
- **method** `EventRegistration registerChangeEvent(short priority, @Nonnull Consumer<ItemContainer.ItemContainerChangeEvent> consumer)`  
  _public_
- **ctor** `registerChangeEvent(priority, consumer)`
- **ctor** `remove(slot)`
- **ctor** `requireNonNull(delegate, "Delegate can't be null!")`
- **ctor** `requireNonNull(globalFilter)`
- **ctor** `return(this.globalFilter == that.globalFilter)`
- **method** `void sendUpdate(@Nonnull Transaction transaction)`  
  _protected_
- **ctor** `sendUpdate(transaction)`
- **method** `void setGlobalFilter(@Nonnull FilterType globalFilter)`  
  _public_
- **method** `void setSlotFilter(FilterActionType actionType, short slot, @Nullable SlotFilter filter)`  
  _public_
- **ctor** `test(actionType, this, slot, itemStack)`
- **method** `boolean testFilter(FilterActionType actionType, short slot, ItemStack itemStack)`  
  _private_
- **method** `V writeAction(Supplier<V> action)`
- **ctor** `writeAction(action)`
- **method** `V writeAction(Function<X, V> action, X x)`
- **ctor** `writeAction(action, x)`

