# server/core/modules/entity/tracker/EntityTrackerSystems$SendPackets.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems$SendPackets.java`

## Types

### class `SendPackets`

```java
public class SendPackets extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `int before`
- `EntityTrackerSystems.EntityViewer> componentType`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `EntityUpdate entityUpdate`
- `Object2IntMap.Entry<Ref<EntityStore>> entry`
- `int i`
- `ThreadLocal<IntList> INT_LIST_THREAD_LOCAL`  
  _final_
- `ObjectIterator<Object2IntMap.Entry<Ref<EntityStore>>> iterator`
- `Iterator<Ref<EntityStore>> iterator1`
- `HytaleLogger LOGGER`  
  _final_
- `int networkId`
- `EntityUpdates packet`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `IntList removedEntities`
- `EntityTrackerSystems.EntityUpdate update`
- `EntityTrackerSystems.EntityViewer viewer`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **method** `new EntityUpdate()`
- **method** `new EntityUpdates()`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getId()`
- **ctor** `getKey()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getValue()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `put(ref, networkId)`
- **ctor** `remove()`
- **ctor** `remove()`
- **method** `public SendPackets(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> componentType)`
- **ctor** `size()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `toRemovedArray()`
- **ctor** `toUpdatesArray()`
- **ctor** `withInitial(it.unimi.dsi.fastutil.ints.IntArrayList::new)`

