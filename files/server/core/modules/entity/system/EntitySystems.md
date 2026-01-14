# server/core/modules/entity/system/EntitySystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/EntitySystems.java`

## Types

### class `EntitySystems`

```java
public class EntitySystems
```

#### Fields

- `Store<ChunkStore> chunkComponentStore`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `T> componentType`
- `EntityTrackerSystems.Visible> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `ColorLight dynamicLight`
- `DynamicLight dynamicLightComponent`
- `DynamicLight> dynamicLightType`
- `EntityChunk entityChunkComponent`
- `SystemGroup<EntityStore> group`  
  _final_
- `NewSpawnComponent newSpawnComponent`
- `NewSpawnComponent newSpawnComponent`
- `NewSpawnComponent> newSpawnComponentType`
- `NewSpawnComponent> newSpawnComponentType`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `TransformComponent transformComponent`
- `ComponentUpdate update`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`
- `World world`

#### Methods / Constructors

- **method** `public ClearFromPrefabMarker(@Nonnull ComponentType<EntityStore, FromPrefab> componentType, @Nonnull SystemGroup<EntityStore> preGroup)`
- **method** `public ClearFromWorldGenMarker(@Nonnull ComponentType<EntityStore, FromWorldGen> componentType, @Nonnull SystemGroup<EntityStore> preGroup)`
- **method** `public ClearMarker(@Nonnull ComponentType<EntityStore, T> componentType, @Nonnull SystemGroup<EntityStore> preGroup)`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `public DynamicLightTracker(@Nonnull ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **ctor** `getChunkRef()`
- **ctor** `getChunkStore()`
- **ctor** `getColorLight()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.dynamicLightType)`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.newSpawnComponentType)`
- **ctor** `getComponent(index, this.newSpawnComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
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
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(dynamicLight != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public OnLoadFromExternal(@Nonnull ComponentType<EntityStore, FromPrefab> fromPrefab, @Nonnull ComponentType<EntityStore, FromWorldGen> fromWorldGen, @Nonnull SystemGroup<EntityStore> group)`
- **ctor** `queueRemove(ref, ComponentUpdateType.DynamicLight)`
- **method** `void queueRemoveFor(@Nonnull Ref<EntityStore> ref, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull ColorLight dynamicLight, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **ctor** `removeComponent(ref, this.componentType)`
- **ctor** `removeEntityReference(ref)`
- **ctor** `super(componentType, preGroup)`
- **ctor** `super(componentType, preGroup)`
- **ctor** `switch(reason)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `unloadEntityReference(ref)`

### class `ClearMarker`

```java
abstract class ClearMarker extends Component<EntityStore>> /* */ extends RefSystem<EntityStore> /* */
```

#### Fields

- `T> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_

#### Methods / Constructors

- **method** `public ClearMarker(@Nonnull ComponentType<EntityStore, T> componentType, @Nonnull SystemGroup<EntityStore> preGroup)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeComponent(ref, this.componentType)`

### class `ClearFromPrefabMarker`

```java
static class ClearFromPrefabMarker extends ClearMarker<FromPrefab> /* */
```

#### Methods / Constructors

- **method** `public ClearFromPrefabMarker(@Nonnull ComponentType<EntityStore, FromPrefab> componentType, @Nonnull SystemGroup<EntityStore> preGroup)`
- **ctor** `super(componentType, preGroup)`

### class `ClearFromWorldGenMarker`

```java
static class ClearFromWorldGenMarker extends ClearMarker<FromWorldGen> /* */
```

#### Methods / Constructors

- **method** `public ClearFromWorldGenMarker(@Nonnull ComponentType<EntityStore, FromWorldGen> componentType, @Nonnull SystemGroup<EntityStore> preGroup)`
- **ctor** `super(componentType, preGroup)`

### class `OnLoadFromExternal`

```java
static class OnLoadFromExternal extends HolderSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `SystemGroup<EntityStore> group`  
  _final_
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public OnLoadFromExternal(@Nonnull ComponentType<EntityStore, FromPrefab> fromPrefab, @Nonnull ComponentType<EntityStore, FromWorldGen> fromWorldGen, @Nonnull SystemGroup<EntityStore> group)`

### class `UnloadEntityFromChunk`

```java
static class UnloadEntityFromChunk extends RefSystem<EntityStore> /* */
```

#### Fields

- `Store<ChunkStore> chunkComponentStore`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `EntityChunk entityChunkComponent`
- `TransformComponent transformComponent`
- `World world`

#### Methods / Constructors

- **ctor** `getChunkRef()`
- **ctor** `getChunkStore()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntityReference(ref)`
- **ctor** `switch(reason)`
- **ctor** `unloadEntityReference(ref)`

### class `DynamicLightTracker`

```java
static class DynamicLightTracker extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `EntityTrackerSystems.Visible> componentType`
- `ColorLight dynamicLight`
- `DynamicLight dynamicLightComponent`
- `DynamicLight> dynamicLightType`
- `Query<EntityStore> query`  
  _final_
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **method** `public DynamicLightTracker(@Nonnull ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **ctor** `getColorLight()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.dynamicLightType)`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(dynamicLight != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueRemove(ref, ComponentUpdateType.DynamicLight)`
- **method** `void queueRemoveFor(@Nonnull Ref<EntityStore> ref, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull ColorLight dynamicLight, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `NewSpawnEntityTrackerUpdate`

```java
static class NewSpawnEntityTrackerUpdate extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `NewSpawnComponent newSpawnComponent`
- `NewSpawnComponent> newSpawnComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.newSpawnComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `NewSpawnTick`

```java
static class NewSpawnTick extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `NewSpawnComponent newSpawnComponent`
- `NewSpawnComponent> newSpawnComponentType`

#### Methods / Constructors

- **ctor** `getComponent(index, this.newSpawnComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

