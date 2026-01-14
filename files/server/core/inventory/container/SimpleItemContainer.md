# server/core/inventory/container/SimpleItemContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/container/SimpleItemContainer.java`

## Types

### class `SimpleItemContainer`

```java
public class SimpleItemContainer extends ItemContainer /* */
```

#### Fields

- `short capacity`  
  _protected_
- `BuilderCodec<SimpleItemContainer> CODEC`  
  _final_
- `boolean droppedItem`
- `return droppedItem`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `SlotFilter filter`
- `FilterType globalFilter`  
  _private_
- `short i`
- `Short2ObjectMap<ItemStack> items`  
  _protected_
- `ItemStack[] itemStacks`
- `ReadWriteLock lock`  
  _final_
- `Int2ObjectConcurrentHashMap<SlotFilter> map`
- `ObjectArrayList<ItemStack> objectArrayList`
- `ItemStack remainder`
- `ItemStack remainder`
- `ItemStack remainder`
- `ItemStack remainder`
- `List<ItemStack> remainderItemStacks`
- `int result`
- `return result`
- `Int2ObjectConcurrentHashMap<SlotFilter>> slotFilters`
- `SimpleItemContainer that`
- `ItemStackTransaction transaction`
- `ItemStackSlotTransaction transaction`
- `ListTransaction<ItemStackTransaction> transaction`
- `ListTransaction<ItemStackSlotTransaction> transaction`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `add(remainder)`
- **ctor** `addItemStack(itemStack)`
- **ctor** `addItemStacks(itemStacks)`
- **ctor** `addItemStacksOrdered(itemStacks)`
- **ctor** `addItemStackToSlot(slot, itemStack)`
- **method** `boolean addOrDropItemStack(@Nonnull ComponentAccessor<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull ItemContainer itemContainer, @Nonnull ItemStack itemStack)`  
  _static_
- **method** `boolean addOrDropItemStack(@Nonnull ComponentAccessor<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull ItemContainer itemContainer, short slot, @Nonnull ItemStack itemStack)`  
  _static_
- **method** `return addOrDropItemStack(store, ref, itemContainer, itemStack)`
- **method** `boolean addOrDropItemStacks(@Nonnull ComponentAccessor<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull ItemContainer itemContainer, List<ItemStack> itemStacks)`  
  _static_
- **ctor** `apply(x)`
- **ctor** `apply(x)`
- **ctor** `build()`
- **method** `boolean cantAddToSlot(short slot, ItemStack itemStack, ItemStack slotItemStack)`  
  _protected_
- **method** `boolean cantDropFromSlot(short slot)`  
  _protected_
- **method** `boolean cantMoveToSlot(ItemContainer fromContainer, short slotFrom)`  
  _protected_
- **method** `boolean cantRemoveFromSlot(short slot)`  
  _protected_
- **ctor** `clear()`
- **method** `SimpleItemContainer clone()`  
  _public_
- **ctor** `dropItem(ref, remainder, store)`
- **ctor** `dropItem(ref, remainder, store)`
- **method** `boolean equals(Object o)`  
  _public_
- **ctor** `equals(that.items)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(slot)`
- **ctor** `get(actionType)`
- **ctor** `get(slot)`
- **ctor** `get(i)`
- **method** `short getCapacity()`  
  _public_
- **method** `ItemStack getItemStack(short slot)`  
  _public_
- **method** `ItemContainer getNewContainer(short capacity)`  
  _static_
- **ctor** `getNewContainer(capacity, SimpleItemContainer::new)`
- **ctor** `getRemainder()`
- **ctor** `getRemainder()`
- **ctor** `getRemainder()`
- **ctor** `getRemainder()`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `if(filter != null)`
- **ctor** `if(o instanceof SimpleItemContainer)`
- **method** `new IllegalArgumentException("Capacity is less than or equal zero! " + capacity + " <= 0")`
- **method** `ClearTransaction internal_clear()`  
  _protected_
- **method** `ItemStack internal_getSlot(short slot)`  
  _protected_
- **method** `return internal_getSlot(slot)`
- **method** `return internal_removeSlot(slot)`
- **method** `ItemStack internal_removeSlot(short slot)`  
  _protected_
- **method** `ItemStack internal_setSlot(short slot, ItemStack itemStack)`  
  _protected_
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `new ObjectArrayList()`
- **ctor** `put(slot, itemStack)`
- **ctor** `put(slot, filter)`
- **ctor** `putAll(other.slotFilters)`
- **method** `V readAction(@Nonnull Supplier<V> action)`
- **method** `V readAction(@Nonnull Function<X, V> action, X x)`
- **method** `new ReentrantReadWriteLock()`
- **ctor** `remove(slot)`
- **ctor** `remove(slot)`
- **ctor** `requireNonNull(globalFilter)`
- **method** `void setGlobalFilter(@Nonnull FilterType globalFilter)`  
  _public_
- **method** `void setSlotFilter(FilterActionType actionType, short slot, @Nullable SlotFilter filter)`  
  _public_
- **method** `new Short2ObjectOpenHashMap(i.capacity)`
- **method** `new Short2ObjectOpenHashMap(capacity)`
- **method** `new Short2ObjectOpenHashMap(other.items)`
- **method** `public SimpleItemContainer(short capacity)`
- **method** `public SimpleItemContainer(@Nonnull SimpleItemContainer other)`
- **method** `new SimpleItemContainer(this)`
- **method** `protected SimpleItemContainer()`
- **ctor** `test(actionType, this, slot, itemStack)`
- **method** `return testFilter(FilterActionType.ADD, slot, itemStack)`
- **method** `return testFilter(FilterActionType.REMOVE, slot, null)`
- **method** `return testFilter(FilterActionType.DROP, slot, null)`
- **method** `boolean testFilter(FilterActionType actionType, short slot, ItemStack itemStack)`  
  _private_
- **method** `boolean tryAddOrderedOrDropItemStacks(@Nonnull ComponentAccessor<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull ItemContainer itemContainer, List<ItemStack> itemStacks)`  
  _static_
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **method** `V writeAction(@Nonnull Supplier<V> action)`
- **method** `V writeAction(@Nonnull Function<X, V> action, X x)`

