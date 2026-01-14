# server/core/modules/entity/tracker/EntityTrackerSystems$EntityUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems$EntityUpdate.java`

## Types

### class `EntityUpdate`

```java
public class EntityUpdate
```

#### Fields

- `EnumSet<ComponentUpdateType> removed`  
  _final_
- `StampedLock removeLock`  
  _final_
- `long stamp`
- `long stamp`
- `List<ComponentUpdate> updates`  
  _final_
- `StampedLock updatesLock`  
  _final_

#### Methods / Constructors

- **ctor** `add(type)`
- **ctor** `add(update)`
- **method** `EntityUpdate clone()`  
  _public_
- **ctor** `copyOf(other.removed)`
- **method** `public EntityUpdate()`
- **method** `public EntityUpdate(@Nonnull EntityUpdate other)`
- **method** `new EntityUpdate(this)`
- **ctor** `noneOf(ComponentUpdateType.class)`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList(other.updates)`
- **method** `void queueRemove(@Nonnull ComponentUpdateType type)`  
  _public_
- **method** `void queueUpdate(@Nonnull ComponentUpdate update)`  
  _public_
- **method** `new StampedLock()`
- **method** `new StampedLock()`
- **ctor** `toArray(x$0 -> new ComponentUpdateType[x$0])`
- **ctor** `toArray(x$0 -> new ComponentUpdate[x$0])`
- **method** `ComponentUpdateType[] toRemovedArray()`  
  _public_
- **method** `ComponentUpdate[] toUpdatesArray()`  
  _public_
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

