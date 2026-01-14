# server/core/modules/entity/tracker/EntityTrackerSystems$Visible.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems$Visible.java`

## Types

### class `Visible`

```java
public class Visible implements Component<EntityStore> /* */
```

#### Fields

- `StampedLock lock`  
  _final_
- `EntityTrackerSystems.EntityViewer> newlyVisibleTo`
- `EntityTrackerSystems.EntityViewer> previousVisibleTo`
- `long stamp`
- `EntityTrackerSystems.EntityViewer> visibleTo`

#### Methods / Constructors

- **method** `void addViewerParallel(Ref<EntityStore> ref, EntityTrackerSystems.EntityViewer entityViewer)`  
  _public_
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `Visible> getComponentType()`
- **ctor** `getVisibleComponentType()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `put(ref, entityViewer)`
- **ctor** `put(ref, entityViewer)`
- **method** `new StampedLock()`
- **ctor** `unlockWrite(stamp)`
- **method** `new Visible()`
- **ctor** `writeLock()`

