# server/core/modules/entity/system/SnapshotSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/SnapshotSystems.java`

## Types

### class `SnapshotSystems`

```java
public class SnapshotSystems
```

#### Fields

- `SnapshotBuffer buffer`
- `SnapshotBuffer buffer`
- `int currentTick`  
  _private_
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `long HISTORY_LENGTH_NS`  
  _static_
- `long historyLength`  
  _private_
- `int historySize`  
  _private_
- `SnapshotSystems.SnapshotWorldInfo info`
- `SnapshotSystems.SnapshotWorldInfo info`
- `SnapshotSystems.SnapshotWorldInfo info`
- `SnapshotSystems.SnapshotWorldInfo info`
- `HytaleLogger LOGGER`  
  _final_
- `int previousHistorySize`
- `Query<EntityStore> query`  
  _final_
- `int tickLength`
- `int tickLengthNanos`  
  _private_
- `TransformComponent transform`
- `World world`

#### Methods / Constructors

- **method** `Resource<EntityStore> clone()`  
  _public_
- **ctor** `firstSet()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getLogger()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `SnapshotWorldInfo> getResourceType()`
- **ctor** `getSnapshotWorldInfoResourceType()`
- **ctor** `getTickStepNanos()`
- **ctor** `getWorld()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `resize(info.historySize)`
- **method** `public SnapshotWorldInfo(int tickLengthNanos, long historyLength, int historySize, int currentTick)`
- **method** `new SnapshotWorldInfo(this.tickLengthNanos, this.historyLength, this.historySize, this.currentTick)`
- **method** `public SnapshotWorldInfo()`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `toNanos(500L)`

### class `Resize`

```java
static class Resize extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `SnapshotSystems.SnapshotWorldInfo info`
- `SnapshotSystems.SnapshotWorldInfo info`
- `int previousHistorySize`
- `int tickLength`
- `World world`

#### Methods / Constructors

- **ctor** `firstSet()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getTickStepNanos()`
- **ctor** `getWorld()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `resize(info.historySize)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `Add`

```java
static class Add extends HolderSystem<EntityStore> /* */
```

#### Fields

- `SnapshotBuffer buffer`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `Capture`

```java
static class Capture extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `SnapshotBuffer buffer`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `SnapshotSystems.SnapshotWorldInfo info`
- `SnapshotSystems.SnapshotWorldInfo info`
- `Query<EntityStore> query`  
  _final_
- `TransformComponent transform`

#### Methods / Constructors

- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `SnapshotWorldInfo`

```java
static class SnapshotWorldInfo implements Resource<EntityStore>
```

#### Fields

- `int currentTick`  
  _private_
- `long historyLength`  
  _private_
- `int historySize`  
  _private_
- `int tickLengthNanos`  
  _private_

#### Methods / Constructors

- **method** `Resource<EntityStore> clone()`  
  _public_
- **method** `SnapshotWorldInfo> getResourceType()`
- **ctor** `getSnapshotWorldInfoResourceType()`
- **method** `public SnapshotWorldInfo(int tickLengthNanos, long historyLength, int historySize, int currentTick)`
- **method** `new SnapshotWorldInfo(this.tickLengthNanos, this.historyLength, this.historySize, this.currentTick)`
- **method** `public SnapshotWorldInfo()`

