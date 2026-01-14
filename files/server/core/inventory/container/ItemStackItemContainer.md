# server/core/inventory/container/ItemStackItemContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/container/ItemStackItemContainer.java`

## Types

### class `ItemStackItemContainer`

```java
public class ItemStackItemContainer extends ItemContainer
```

#### Fields

- `short capacity`  
  _final_
- `Short capacity`
- `KeyedCodec<Short> CAPACITY_CODEC`  
  _static_
- `KeyedCodec<BsonDocument> CONTAINER_CODEC`  
  _static_
- `BsonDocument containerDocument`
- `BsonDocument containerDocument`
- `BsonDocument containerDocument`
- `BsonDocument containerDocument`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `SlotFilter filter`
- `FilterType globalFilter`  
  _private_
- `short i`
- `return i`
- `short i`
- `ItemStack[] items`  
  _protected_
- `ItemStack[] items`
- `KeyedCodec<ItemStack[]> ITEMS_CODEC`  
  _static_
- `ItemStack itemStack`
- `ItemStack itemStack`
- `ItemStack itemStack`
- `ItemStack itemStack`
- `ItemStack itemStack`
- `ItemStackItemContainer itemStackItemContainer`
- `ItemStackItemContainer itemStackItemContainer`
- `return itemStackItemContainer`
- `ItemStackItemContainer itemStackItemContainer`
- `return itemStackItemContainer`
- `short itemStackSlot`  
  _final_
- `ReadWriteLock lock`  
  _final_
- `Int2ObjectConcurrentHashMap<SlotFilter> map`
- `BsonDocument newMetadata`
- `BsonDocument newMetadata`
- `BsonDocument newMetadata`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `ItemStack old`
- `return old`
- `ItemStack old`
- `return old`
- `ItemStack[] oldItems`
- `ItemStack originalItemStack`  
  _final_
- `ItemContainer parentContainer`  
  _final_
- `Int2ObjectConcurrentHashMap<SlotFilter>> slotFilters`
- `int tagIndex`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `apply(x)`
- **ctor** `apply(x)`
- **method** `new BsonDocument()`
- **method** `new BsonDocument()`
- **method** `new BsonDocument()`
- **method** `new BsonDocument()`
- **method** `boolean cantAddToSlot(short slot, ItemStack itemStack, ItemStack slotItemStack)`  
  _protected_
- **method** `boolean cantDropFromSlot(short slot)`  
  _protected_
- **method** `boolean cantMoveToSlot(ItemContainer fromContainer, short slotFrom)`  
  _protected_
- **method** `boolean cantRemoveFromSlot(short slot)`  
  _protected_
- **method** `ItemContainer clone()`  
  _public_
- **method** `ItemStackItemContainer ensureConfiguredContainer(@Nonnull ItemContainer itemContainer, short slot, @Nonnull ItemStackContainerConfig config)`  
  _static_
- **method** `ItemStackItemContainer ensureContainer(@Nonnull ItemContainer itemContainer, short slot, short capacity)`  
  _static_
- **ctor** `for(i = 0; i < itemStackItemContainer.getCapacity()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(actionType)`
- **ctor** `get(slot)`
- **method** `short getCapacity()`  
  _public_
- **method** `ItemStackItemContainer getContainer(@Nonnull ItemContainer itemContainer, short slot)`  
  _static_
- **ctor** `getContainer(itemContainer, slot)`
- **ctor** `getContainer(itemContainer, slot)`
- **ctor** `getFromMetadataOrNull(CONTAINER_CODEC)`
- **ctor** `getItemStack(this.itemStackSlot)`
- **method** `ItemStack getItemStack(short slot)`  
  _public_
- **ctor** `getItemStack(slot)`
- **ctor** `getItemStack(slot)`
- **ctor** `getItemStack(slot)`
- **ctor** `getItemStack(slot)`
- **method** `short getItemStackSlot()`  
  _public_
- **ctor** `getMetadata()`
- **ctor** `getMetadata()`
- **ctor** `getMetadata()`
- **method** `ItemStack getOriginalItemStack()`  
  _public_
- **method** `ItemContainer getParentContainer()`  
  _public_
- **ctor** `getTagIndex()`
- **ctor** `if(filter != null)`
- **ctor** `if(fromContainer == this.parentContainer && slotFrom == this.itemStackSlot)`
- **ctor** `if(containerDocument == null)`
- **ctor** `if(containerDocument == null)`
- **ctor** `if(tagIndex != Integer.MIN_VALUE)`
- **method** `new IllegalArgumentException("Capacity must be > 0")`
- **method** `new IllegalArgumentException("Item stack is empty!")`
- **method** `new IllegalArgumentException("Capacity must be > 0")`
- **method** `new IllegalStateException("Item stack container is empty")`
- **method** `new IllegalStateException("Item stack in parent container changed!")`
- **method** `new IllegalStateException("Item stack container is empty!")`
- **method** `new IllegalStateException("Item stack already has a container!")`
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
- **method** `boolean isItemStackValid()`  
  _public_
- **ctor** `isSameItemType(itemStack, this.originalItemStack)`
- **method** `private ItemStackItemContainer(ItemContainer parentContainer, short itemStackSlot, ItemStack originalItemStack, short capacity, ItemStack[] items)`
- **method** `new ItemStackItemContainer(itemContainer, slot, itemStack, capacity, new ItemStack[capacity])`
- **method** `new ItemStackItemContainer(itemContainer, slot, itemStack, capacity, new ItemStack[capacity])`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `ItemStackItemContainer makeContainerWithCapacity(@Nonnull ItemContainer itemContainer, short slot, short capacity)`  
  _static_
- **ctor** `put(slot, filter)`
- **method** `V readAction(@Nonnull Supplier<V> action)`
- **method** `V readAction(@Nonnull Function<X, V> action, X x)`
- **method** `new ReentrantReadWriteLock()`
- **ctor** `remove(slot)`
- **method** `void setGlobalFilter(@Nonnull FilterType globalFilter)`  
  _public_
- **method** `void setSlotFilter(FilterActionType actionType, short slot, @Nullable SlotFilter filter)`  
  _public_
- **ctor** `test(actionType, this, slot, itemStack)`
- **method** `return testFilter(FilterActionType.ADD, slot, itemStack)`
- **method** `boolean testFilter(FilterActionType actionType, short slot, ItemStack itemStack)`  
  _private_
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **method** `new UnsupportedOperationException("Item stack containers don't support clone")`
- **method** `V writeAction(@Nonnull Supplier<V> action)`
- **method** `V writeAction(@Nonnull Function<X, V> action, X x)`
- **ctor** `writeToItemStack(this.parentContainer, this.itemStackSlot, this.originalItemStack, this.items)`
- **ctor** `writeToItemStack(this.parentContainer, this.itemStackSlot, this.originalItemStack, this.items)`
- **ctor** `writeToItemStack(this.parentContainer, this.itemStackSlot, this.originalItemStack, this.items)`
- **method** `void writeToItemStack(@Nonnull ItemContainer itemContainer, short slot, ItemStack originalItemStack, ItemStack[] items)`  
  _static_

