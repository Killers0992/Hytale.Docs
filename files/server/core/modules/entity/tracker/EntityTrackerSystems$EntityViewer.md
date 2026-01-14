# server/core/modules/entity/tracker/EntityTrackerSystems$EntityViewer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems$EntityViewer.java`

## Types

### class `EntityViewer`

```java
public class EntityViewer implements Component<EntityStore> /* */
```

#### Fields

- `int hiddenCount`  
  _public_
- `int lodExcludedCount`  
  _public_
- `IPacketReceiver packetReceiver`  
  _public_
- `Object2IntMap<Ref<EntityStore>> sent`  
  _public_
- `EntityTrackerSystems.EntityUpdate> updates`
- `int viewRadiusBlocks`  
  _public_
- `Set<Ref<EntityStore>> visible`  
  _public_

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `defaultReturnValue(-1)`
- **ctor** `defaultReturnValue(-1)`
- **method** `public EntityViewer(int viewRadiusBlocks, IPacketReceiver packetReceiver)`
- **method** `public EntityViewer(@Nonnull EntityViewer other)`
- **method** `new EntityViewer(this)`
- **method** `EntityViewer> getComponentType()`
- **ctor** `getEntityViewerComponentType()`
- **method** `new IllegalArgumentException("Entity is not visible!")`
- **method** `new IllegalArgumentException("Entity is not visible!")`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2IntOpenHashMap(other.sent)`
- **method** `new ObjectOpenHashSet()`
- **method** `void queueRemove(Ref<EntityStore> ref, ComponentUpdateType type)`  
  _public_
- **ctor** `queueRemove(type)`
- **method** `void queueUpdate(Ref<EntityStore> ref, ComponentUpdate update)`  
  _public_
- **ctor** `queueUpdate(update)`

