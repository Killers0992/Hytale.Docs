# server/core/modules/entity/tracker/EntityTrackerSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems.java`

## Types

### class `EntityTrackerSystems`

```java
public class EntityTrackerSystems
```

#### Fields

- `int before`
- `EntityTrackerSystems.EntityViewer> componentType`
- `EntityTrackerSystems.EntityViewer> componentType`
- `EntityTrackerSystems.Visible> componentType`
- `EntityTrackerSystems.Visible> componentType`
- `EntityTrackerSystems.Visible> componentType`
- `EntityTrackerSystems.EntityViewer> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `EffectControllerComponent effectControllerComponent`
- `EffectControllerComponent> effectControllerComponentType`
- `Ref<EntityStore> entityRef`
- `com.hypixel.hytale.protocol.EntityUpdate entityUpdate`
- `EntityTrackerSystems.EntityViewer entityViewer`
- `EntityTrackerSystems.EntityViewer> entityViewerComponentType`
- `EntityTrackerSystems.EntityViewer> entityViewerComponentType`
- `Object2IntMap.Entry<Ref<EntityStore>> entry`
- `return false`
- `return false`
- `SystemGroup<EntityStore> FIND_VISIBLE_ENTITIES_GROUP`  
  _final_
- `int hiddenCount`  
  _public_
- `int i`
- `ThreadLocal<IntList> INT_LIST_THREAD_LOCAL`  
  _final_
- `ObjectIterator<Object2IntMap.Entry<Ref<EntityStore>>> iterator`
- `Iterator<Ref<EntityStore>> iterator1`
- `StampedLock lock`  
  _final_
- `int lodExcludedCount`  
  _public_
- `HytaleLogger LOGGER`  
  _final_
- `int networkId`
- `int networkId`
- `EntityTrackerSystems.EntityViewer> newlyVisibleTo`
- `ObjectIterator<Ref<EntityStore>> objectIterator`
- `EntityTrackerSystems.EntityViewer> oldVisibleTo`
- `EntityUpdates packet`
- `EntityUpdates packet`
- `IPacketReceiver packetReceiver`  
  _public_
- `Vector3d position`
- `EntityTrackerSystems.EntityViewer> previousVisibleTo`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `SystemGroup<EntityStore> QUEUE_UPDATE_GROUP`  
  _final_
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `EnumSet<ComponentUpdateType> removed`  
  _final_
- `IntList removedEntities`
- `StampedLock removeLock`  
  _final_
- `ObjectList<Ref<EntityStore>> results`
- `Object2IntMap<Ref<EntityStore>> sent`  
  _public_
- `SpatialStructure<Ref<EntityStore>> spatialStructure`
- `long stamp`
- `long stamp`
- `long stamp`
- `TransformComponent transform`
- `return true`
- `return true`
- `ComponentUpdate update`
- `ComponentUpdate update`
- `EntityTrackerSystems.EntityUpdate update`
- `List<ComponentUpdate> updates`  
  _final_
- `EntityTrackerSystems.EntityUpdate> updates`
- `StampedLock updatesLock`  
  _final_
- `EntityViewer viewer`
- `EntityViewer viewer`
- `EntityTrackerSystems.EntityViewer viewer`
- `EntityTrackerSystems.EntityViewer viewer`
- `EntityTrackerSystems.EntityViewer viewer`
- `Ref<EntityStore> viewerRef`
- `int viewRadiusBlocks`  
  _public_
- `Visible visible`
- `Set<Ref<EntityStore>> visible`  
  _public_
- `EntityTrackerSystems.Visible visible`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`
- `EntityTrackerSystems.Visible> visibleComponentType`
- `EntityTrackerSystems.Visible> visibleComponentType`
- `EntityTrackerSystems.EntityViewer> visibleTo`

#### Methods / Constructors

- **ctor** `add(type)`
- **ctor** `add(update)`
- **method** `public AddToVisible(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> entityViewerComponentType, ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType)`
- **method** `void addViewerParallel(Ref<EntityStore> ref, EntityTrackerSystems.EntityViewer entityViewer)`  
  _public_
- **ctor** `addViewerParallel(viewerRef, viewer)`
- **ctor** `clear(viewerRef, store)`
- **method** `boolean clear(@Nonnull Ref<EntityStore> viewerRef, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `public ClearEntityViewers(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> componentType)`
- **method** `public ClearPreviouslyVisible(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **method** `EntityUpdate clone()`  
  _public_
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `public CollectVisible(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> componentType)`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **ctor** `consumeChanges()`
- **ctor** `copyOf(other.removed)`
- **ctor** `createInitUpdates()`
- **ctor** `defaultReturnValue(-1)`
- **ctor** `defaultReturnValue(-1)`
- **method** `boolean despawnAll(@Nonnull Ref<EntityStore> viewerRef, @Nonnull Store<EntityStore> store)`  
  _static_
- **method** `public EffectControllerSystem(@Nonnull ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType, @Nonnull ComponentType<EntityStore, EffectControllerComponent> effectControllerComponentType)`
- **ctor** `ensureComponent(ref, this.visibleComponentType)`
- **method** `public EnsureVisibleComponent(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> entityViewerComponentType, ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType)`
- **method** `public EntityUpdate()`
- **method** `public EntityUpdate(@Nonnull EntityUpdate other)`
- **method** `new EntityUpdate(this)`
- **ctor** `EntityUpdate()`
- **method** `new EntityUpdates()`
- **method** `new EntityUpdates()`
- **method** `public EntityViewer(int viewRadiusBlocks, IPacketReceiver packetReceiver)`
- **method** `public EntityViewer(@Nonnull EntityViewer other)`
- **method** `new EntityViewer(this)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.entityViewerComponentType)`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.effectControllerComponentType)`
- **ctor** `getComponent(index, this.componentType)`
- **method** `EntityViewer> getComponentType()`
- **method** `Visible> getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEntityViewerComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getId()`
- **ctor** `getKey()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getSpatialStructure()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getValue()`
- **ctor** `getVisibleComponentType()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **method** `new IllegalArgumentException("Entity is not visible!")`
- **method** `new IllegalArgumentException("Entity is not visible!")`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `noneOf(ComponentUpdateType.class)`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2IntOpenHashMap(other.sent)`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList(other.updates)`
- **method** `new ObjectOpenHashSet()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `put(viewerRef, networkId)`
- **ctor** `put(ref, entityViewer)`
- **ctor** `put(ref, entityViewer)`
- **ctor** `put(ref, networkId)`
- **ctor** `queueFullUpdate(entityRef, effectControllerComponent, visibleComponent.newlyVisibleTo)`
- **method** `void queueFullUpdate(@Nonnull Ref<EntityStore> ref, @Nonnull EffectControllerComponent effectControllerComponent, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void queueRemove(@Nonnull ComponentUpdateType type)`  
  _public_
- **method** `void queueRemove(Ref<EntityStore> ref, ComponentUpdateType type)`  
  _public_
- **ctor** `queueRemove(type)`
- **method** `void queueUpdate(@Nonnull ComponentUpdate update)`  
  _public_
- **method** `void queueUpdate(Ref<EntityStore> ref, ComponentUpdate update)`  
  _public_
- **ctor** `queueUpdate(update)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdatesFor(entityRef, effectControllerComponent, visibleComponent.visibleTo, visibleComponent.newlyVisibleTo)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull EffectControllerComponent effectControllerComponent, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> exclude)`  
  _static_
- **ctor** `registerSystemGroup()`
- **ctor** `registerSystemGroup()`
- **ctor** `remove(viewerRef)`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `removeComponent(this.componentType)`
- **method** `public RemoveEmptyVisibleComponent(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **ctor** `removeInt(viewerRef)`
- **method** `public RemoveVisibleComponent(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **method** `public SendPackets(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> componentType)`
- **ctor** `size()`
- **method** `new StampedLock()`
- **method** `new StampedLock()`
- **method** `new StampedLock()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `toArray(x$0 -> new ComponentUpdateType[x$0])`
- **ctor** `toArray(x$0 -> new ComponentUpdate[x$0])`
- **ctor** `toIntArray()`
- **method** `ComponentUpdateType[] toRemovedArray()`  
  _public_
- **ctor** `toRemovedArray()`
- **method** `ComponentUpdate[] toUpdatesArray()`  
  _public_
- **ctor** `toUpdatesArray()`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **method** `public Visible()`
- **method** `new Visible()`
- **ctor** `withInitial(it.unimi.dsi.fastutil.ints.IntArrayList::new)`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

### class `EntityUpdate`

```java
static class EntityUpdate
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

### class `EntityViewer`

```java
static class EntityViewer implements Component<EntityStore>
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

### class `Visible`

```java
static class Visible implements Component<EntityStore> /* */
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
- **method** `public Visible()`
- **method** `new Visible()`
- **ctor** `writeLock()`

### class `ClearEntityViewers`

```java
static class ClearEntityViewers extends EntityTickingSystem<EntityStore>
```

#### Fields

- `EntityTrackerSystems.EntityViewer> componentType`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `EntityTrackerSystems.EntityViewer viewer`

#### Methods / Constructors

- **ctor** `clear()`
- **method** `public ClearEntityViewers(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> componentType)`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `CollectVisible`

```java
static class CollectVisible extends EntityTickingSystem<EntityStore>
```

#### Fields

- `EntityTrackerSystems.EntityViewer> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EntityTrackerSystems.EntityViewer entityViewer`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `ObjectList<Ref<EntityStore>> results`
- `SpatialStructure<Ref<EntityStore>> spatialStructure`
- `TransformComponent transform`

#### Methods / Constructors

- **method** `public CollectVisible(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> componentType)`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSpatialStructure()`
- **ctor** `getThreadLocalReferenceList()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `ClearPreviouslyVisible`

```java
static class ClearPreviouslyVisible extends EntityTickingSystem<EntityStore>
```

#### Fields

- `EntityTrackerSystems.Visible> componentType`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `EntityTrackerSystems.EntityViewer> oldVisibleTo`
- `EntityTrackerSystems.Visible visible`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **method** `public ClearPreviouslyVisible(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `EnsureVisibleComponent`

```java
static class EnsureVisibleComponent extends EntityTickingSystem<EntityStore>
```

#### Fields

- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `EntityTrackerSystems.EntityViewer> entityViewerComponentType`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **ctor** `ensureComponent(ref, this.visibleComponentType)`
- **method** `public EnsureVisibleComponent(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> entityViewerComponentType, ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `AddToVisible`

```java
static class AddToVisible extends EntityTickingSystem<EntityStore>
```

#### Fields

- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `EntityTrackerSystems.EntityViewer> entityViewerComponentType`
- `EntityTrackerSystems.EntityViewer viewer`
- `Ref<EntityStore> viewerRef`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `public AddToVisible(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> entityViewerComponentType, ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType)`
- **ctor** `addViewerParallel(viewerRef, viewer)`
- **ctor** `getComponent(index, this.entityViewerComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `RemoveEmptyVisibleComponent`

```java
static class RemoveEmptyVisibleComponent extends EntityTickingSystem<EntityStore>
```

#### Fields

- `EntityTrackerSystems.Visible> componentType`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`

#### Methods / Constructors

- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public RemoveEmptyVisibleComponent(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `RemoveVisibleComponent`

```java
static class RemoveVisibleComponent extends HolderSystem<EntityStore> /* */
```

#### Fields

- `EntityTrackerSystems.Visible> componentType`

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `removeComponent(this.componentType)`
- **method** `public RemoveVisibleComponent(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`

### class `EffectControllerSystem`

```java
static class EffectControllerSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `EffectControllerComponent effectControllerComponent`
- `EffectControllerComponent> effectControllerComponentType`
- `Ref<EntityStore> entityRef`
- `Query<EntityStore> query`  
  _final_
- `ComponentUpdate update`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **ctor** `consumeChanges()`
- **ctor** `createInitUpdates()`
- **method** `public EffectControllerSystem(@Nonnull ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType, @Nonnull ComponentType<EntityStore, EffectControllerComponent> effectControllerComponentType)`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.effectControllerComponentType)`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueFullUpdate(entityRef, effectControllerComponent, visibleComponent.newlyVisibleTo)`
- **method** `void queueFullUpdate(@Nonnull Ref<EntityStore> ref, @Nonnull EffectControllerComponent effectControllerComponent, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdatesFor(entityRef, effectControllerComponent, visibleComponent.visibleTo, visibleComponent.newlyVisibleTo)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull EffectControllerComponent effectControllerComponent, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> exclude)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `SendPackets`

```java
static class SendPackets extends EntityTickingSystem<EntityStore>
```

#### Fields

- `int before`
- `EntityTrackerSystems.EntityViewer> componentType`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `com.hypixel.hytale.protocol.EntityUpdate entityUpdate`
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
- **ctor** `EntityUpdate()`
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

