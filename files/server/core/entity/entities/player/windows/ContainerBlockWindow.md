# server/core/entity/entities/player/windows/ContainerBlockWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/windows/ContainerBlockWindow.java`

## Types

### class `ContainerBlockWindow`

```java
public class ContainerBlockWindow extends BlockWindow /* */ implements ItemContainerWindow /* */ implements ItemContainerWindow /* */
```

#### Fields

- `Item item`
- `ItemContainer itemContainer`  
  _final_
- `Player playerComponent`
- `SortItemsAction sortAction`
- `SortType sortType`
- `return true`
- `JsonObject windowData`  
  _final_

#### Methods / Constructors

- **method** `public ContainerBlockWindow(int x, int y, int z, int rotationIndex, @Nonnull BlockType blockType, @Nonnull ItemContainer itemContainer)`
- **ctor** `fromPacket(sortAction.sortType)`
- **method** `JsonObject getData()`  
  _public_
- **ctor** `getItem()`
- **method** `ItemContainer getItemContainer()`  
  _public_
- **method** `void handleAction(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull WindowAction action)`  
  _public_
- **ctor** `if(action instanceof SortItemsAction)`
- **ctor** `invalidate()`
- **method** `new JsonObject()`
- **method** `void onClose0()`  
  _public_
- **method** `boolean onOpen0()`  
  _public_
- **ctor** `setSortType(sortType)`
- **ctor** `sortItems(sortType)`
- **ctor** `super(WindowType.Container, x, y, z, rotationIndex, blockType)`

