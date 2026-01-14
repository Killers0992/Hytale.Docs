# server/core/universe/world/meta/state/ItemContainerState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/state/ItemContainerState.java`

## Types

### class `ItemContainerState`

```java
public class ItemContainerState extends BlockState /* */ implements ItemContainerBlockState, DestroyableBlockState, MarkerBlockState /* */ implements ItemContainerBlockState, DestroyableBlockState, MarkerBlockState /* */
```

#### Fields

- `List<ItemStack> allItemStacks`
- `boolean allowViewing`  
  _protected_
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `Vector3i blockPosition`
- `short capacity`
- `short capacity`  
  _private_
- `WorldChunk chunk`
- `WorldChunk chunk`
- `Codec<ItemContainerState> CODEC`  
  _final_
- `BuilderCodec<ItemContainerStateData> CODEC`  
  _final_
- `boolean custom`  
  _protected_
- `String droplist`  
  _protected_
- `Vector3d dropPosition`
- `return false`
- `SimpleItemContainer itemContainer`  
  _protected_
- `ItemContainerStateData itemContainerStateData`
- `WorldMapManager.MarkerReference marker`  
  _protected_
- `ObjectArrayList objectArrayList`
- `StateData stateData`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `return true`
- `return true`
- `return true`
- `ContainerBlockWindow> windows`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `add(0.5D, 0.0D, 0.5D)`
- **ctor** `addEntities(arrayOfHolder, AddReason.SPAWN)`
- **ctor** `build()`
- **ctor** `build()`
- **method** `boolean canOpen(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `closeAndRemoveAll(this.windows)`
- **ctor** `dropAllItemStacks()`
- **ctor** `getBlockPosition()`
- **ctor** `getCapacity()`
- **method** `short getCapacity()`  
  _public_
- **ctor** `getChunk()`
- **ctor** `getChunk()`
- **method** `String getDroplist()`  
  _public_
- **method** `ItemContainer getItemContainer()`  
  _public_
- **ctor** `getState()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **method** `ContainerBlockWindow> getWindows()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(stateData instanceof ItemContainerStateData)`
- **method** `boolean initialize(@Nonnull BlockType blockType)`  
  _public_
- **method** `boolean isAllowViewing()`  
  _public_
- **ctor** `markNeedsSave()`
- **ctor** `markNeedsSave()`
- **ctor** `markNeedsSave()`
- **ctor** `markNeedsSave()`
- **ctor** `markNeedsSave()`
- **ctor** `markNeedsSave()`
- **method** `new ObjectArrayList()`
- **method** `void onDestroy()`  
  _public_
- **method** `void onItemChange(ItemContainer.ItemContainerChangeEvent event)`  
  _public_
- **method** `void onOpen(@Nonnull Ref<EntityStore> ref, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `registerChangeEvent(EventPriority.LAST, this::onItemChange)`
- **ctor** `remove()`
- **method** `void setAllowViewing(boolean allowViewing)`  
  _public_
- **method** `void setCustom(boolean custom)`  
  _public_
- **method** `void setDroplist(@Nullable String droplist)`  
  _public_
- **method** `void setItemContainer(SimpleItemContainer itemContainer)`  
  _public_
- **method** `void setMarker(WorldMapManager.MarkerReference marker)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

### class `ItemContainerStateData`

```java
static class ItemContainerStateData extends StateData /* */
```

#### Fields

- `short capacity`  
  _private_
- `BuilderCodec<ItemContainerStateData> CODEC`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `short getCapacity()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

