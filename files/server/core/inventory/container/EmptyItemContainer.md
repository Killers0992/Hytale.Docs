# server/core/inventory/container/EmptyItemContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/container/EmptyItemContainer.java`

## Types

### class `EmptyItemContainer`

```java
public class EmptyItemContainer extends ItemContainer /* */
```

#### Fields

- `BuilderCodec<EmptyItemContainer> CODEC`  
  _final_
- `ItemContainer.ItemContainerChangeEvent> EVENT_REGISTRATION`
- `return EVENT_REGISTRATION`
- `return false`
- `return false`
- `return false`
- `return false`
- `EmptyItemContainer INSTANCE`  
  _final_
- `return INSTANCE`

#### Methods / Constructors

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
- **method** `ClearTransaction clear()`  
  _public_
- **method** `EmptyItemContainer clone()`  
  _public_
- **method** `new EmptyItemContainer()`
- **ctor** `emptyList()`
- **ctor** `emptyMap()`
- **method** `void forEach(ShortObjectConsumer<ItemStack> action)`  
  _public_
- **ctor** `get()`
- **ctor** `get()`
- **method** `short getCapacity()`  
  _public_
- **method** `ClearTransaction internal_clear()`  
  _protected_
- **method** `ItemStack internal_getSlot(short slot)`  
  _protected_
- **method** `ItemStack internal_removeSlot(short slot)`  
  _protected_
- **method** `ItemStack internal_setSlot(short slot, ItemStack itemStack)`  
  _protected_
- **method** `V readAction(@Nonnull Supplier<V> action)`
- **method** `V readAction(@Nonnull Function<X, V> action, X x)`
- **method** `EventRegistration registerChangeEvent(short priority, Consumer<ItemContainer.ItemContainerChangeEvent> consumer)`  
  _public_
- **method** `List<ItemStack> removeAllItemStacks()`  
  _public_
- **method** `void setGlobalFilter(FilterType globalFilter)`  
  _public_
- **method** `void setSlotFilter(FilterActionType actionType, short slot, SlotFilter filter)`  
  _public_
- **method** `ItemWithAllMetadata> toProtocolMap()`
- **ctor** `validateSlotIndex(slot, 0)`
- **method** `V writeAction(@Nonnull Supplier<V> action)`
- **method** `V writeAction(@Nonnull Function<X, V> action, X x)`

