# server/core/entity/entities/player/windows/WindowManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/windows/WindowManager.java`

## Types

### class `WindowManager`

```java
public class WindowManager
```

#### Fields

- `OpenWindow addedPacket`
- `ExtraResources extraResources`
- `ExtraResources extraResources`
- `ExtraResources extraResources`
- `int id`
- `int id`
- `ItemContainer itemContainer`
- `ItemContainerWindow itemContainerWindow`
- `Iterator<W> iterator`
- `HytaleLogger LOGGER`  
  _final_
- `MaterialContainerWindow materialContainerWindow`
- `return null`
- `return null`
- `return null`
- `return null`
- `ObjectArrayList objectArrayList`
- `ObjectListIterator<OpenWindow> objectListIterator`
- `Window oldWindow`
- `OpenWindow packet`
- `PlayerRef playerRef`  
  _private_
- `InventorySection section`
- `InventorySection section`
- `InventorySection section`
- `Window window`
- `return window`
- `Window window`
- `Int2ObjectConcurrentHashMap<EventRegistration> windowChangeEvents`  
  _final_
- `AtomicInteger windowId`  
  _final_
- `Int2ObjectConcurrentHashMap<Window> windows`  
  _final_

#### Methods / Constructors

- **ctor** `add(packet)`
- **method** `new AtomicInteger(1)`
- **method** `UpdateWindow clientOpenWindow(@Nonnull Window window)`  
  _public_
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **method** `void closeAllWindows()`  
  _public_
- **method** `void closeAndRemoveAll(@Nonnull Map<UUID, W> windows)`
- **ctor** `closeWindow(0)`
- **ctor** `closeWindow(id)`
- **ctor** `closeWindow(addedPacket.id)`
- **method** `Window closeWindow(int id)`  
  _public_
- **ctor** `consumeIsDirty()`
- **ctor** `consumeNeedRebuild()`
- **ctor** `for(Window window : windows)`
- **ctor** `for(ObjectListIterator<OpenWindow> objectListIterator = objectArrayList.iterator()`
- **ctor** `forEnclosingClass()`
- **ctor** `get(id)`
- **ctor** `getItemContainer()`
- **method** `Window getWindow(int id)`  
  _public_
- **ctor** `getWindow(id)`
- **method** `List<Window> getWindows()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(oldWindow != null)`
- **ctor** `if(oldWindow instanceof ItemContainerWindow)`
- **ctor** `if(window instanceof ItemContainerWindow)`
- **ctor** `if(window instanceof MaterialContainerWindow)`
- **ctor** `if(window instanceof ItemContainerWindow)`
- **ctor** `if(window instanceof MaterialContainerWindow)`
- **ctor** `if(packet != null)`
- **ctor** `if(window instanceof ItemContainerWindow)`
- **ctor** `if(window instanceof ItemContainerWindow)`
- **ctor** `if(window instanceof MaterialContainerWindow)`
- **ctor** `if(window instanceof ItemContainerWindow)`
- **ctor** `if(window == null)`
- **ctor** `if(window != null)`
- **method** `new IllegalArgumentException("id is outside of the range, use addWindow")`
- **method** `new IllegalArgumentException("id is invalid, can't be 0 or -1")`
- **method** `new IllegalArgumentException("Window " + id + " already exists")`
- **method** `new IllegalArgumentException("Window id -1 is invalid!")`
- **method** `new IllegalArgumentException("Window id -1 is invalid!")`
- **method** `new IllegalStateException("Window id " + id + " is invalid!")`
- **method** `void init(@Nonnull PlayerRef playerRef)`  
  _public_
- **ctor** `init(this.playerRef, this)`
- **method** `new Int2ObjectConcurrentHashMap()`
- **method** `new Int2ObjectConcurrentHashMap()`
- **ctor** `invalidate()`
- **ctor** `iterator()`
- **method** `void markWindowChanged(int id)`  
  _public_
- **ctor** `next()`
- **method** `new ObjectArrayList()`
- **ctor** `onClose()`
- **ctor** `onClose()`
- **method** `OpenWindow openWindow(@Nonnull Window window)`  
  _public_
- **ctor** `openWindow(window)`
- **method** `List<OpenWindow> openWindows(@Nonnull Window... windows)`  
  _public_
- **ctor** `remove(0)`
- **ctor** `remove(id)`
- **ctor** `remove()`
- **ctor** `setId(-1)`
- **ctor** `setId(-1)`
- **ctor** `setId(id)`
- **ctor** `setWindow(id, window)`
- **method** `void setWindow(int id, @Nonnull Window window)`  
  _public_
- **ctor** `setWindow0(0, window)`
- **ctor** `setWindow0(id, window)`
- **method** `void setWindow0(int id, @Nonnull Window window)`  
  _private_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_
- **ctor** `unregister()`
- **ctor** `unregister()`
- **method** `void updateWindow(@Nonnull Window window)`  
  _public_
- **ctor** `updateWindow(window)`
- **method** `void updateWindows()`  
  _public_
- **method** `void validateWindows()`  
  _public_

