# server/npc/systems/RoleSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/RoleSystems.java`

## Types

### class `RoleSystems`

```java
public class RoleSystems
```

#### Fields

- `MotionController activeMotionController`
- `Ref[] arrayOfRef`
- `boolean benchmarking`
- `BoundingBox boundingBoxComponent`
- `BoundingBox> boundingBoxComponentType`
- `DeathComponent deathComponent`
- `DeathComponent> deathComponentType`
- `RoleDebugDisplay debugDisplay`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `List<Ref<EntityStore>> entities`
- `ThreadLocal<List<Ref<EntityStore>>> ENTITY_LIST`  
  _final_
- `EntitySupport entitySupport`
- `Frozen> frozenComponentType`
- `int i`
- `int index`
- `boolean isAllNpcFrozen`
- `MarkedEntitySupport markedEntitySupport`
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `NewSpawnComponent> newSpawnComponentType`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `NPCEntity> npcComponentType`
- `NPCEntity> npcComponentType`
- `NPCEntity> npcComponentType`
- `NPCEntity> npcComponentType`
- `Player playerComponent`
- `Player> playerComponentType`
- `PlayerSettings playerSettingsComponent`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `Role role`
- `Role role`
- `Role role`
- `Role role`
- `Role role`
- `Role role`
- `long start`
- `StepComponent stepComponent`
- `StepComponent> stepComponentType`
- `Ref<EntityStore> targetReference`
- `float tickLength`
- `TransformComponent> transformComponentType`
- `World world`

#### Methods / Constructors

- **ctor** `activate()`
- **ctor** `activate()`
- **ctor** `activate()`
- **method** `public BehaviourTickSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType, @Nonnull ComponentType<EntityStore, StepComponent> stepComponentType)`
- **ctor** `catch(NullPointerException|IllegalArgumentException|IllegalStateException e)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear(dt)`
- **ctor** `clearDamageData()`
- **ctor** `clearOnce()`
- **ctor** `clearOnceIfNeeded()`
- **ctor** `clearOverrides()`
- **ctor** `deactivate()`
- **ctor** `display(role, index, archetypeChunk, commandBuffer)`
- **ctor** `for(int i = 0; i < arrayOfRef.length; i++)`
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `for(Ref<EntityStore> entityReference : entities)`
- **ctor** `get()`
- **ctor** `getActiveMotionController()`
- **ctor** `getComponent(this.npcComponentType)`
- **ctor** `getComponent(this.modelComponentType)`
- **ctor** `getComponent(this.boundingBoxComponentType)`
- **ctor** `getComponent(this.npcComponentType)`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponent(targetReference, this.playerComponentType)`
- **ctor** `getComponent(targetReference, this.deathComponentType)`
- **ctor** `getComponent(entityReference, this.stepComponentType)`
- **ctor** `getComponent(entityReference, this.npcComponentType)`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getDebugDisplay()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEntitySupport()`
- **ctor** `getEntityTargets()`
- **ctor** `getMarkedEntitySupport()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getRole()`
- **ctor** `getRole()`
- **ctor** `getRole()`
- **ctor** `getRole()`
- **ctor** `getRole()`
- **ctor** `getRole()`
- **ctor** `getTickLength()`
- **ctor** `getWorld()`
- **ctor** `if(deathComponent != null)`
- **ctor** `if(benchmarking)`
- **ctor** `invalidateCachedHorizontalSpeedMultiplier()`
- **ctor** `isAllNPCFrozen()`
- **ctor** `isBenchmarkingRole()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `nanoTime()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public PostBehaviourSupportTickSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`
- **method** `public PreBehaviourSupportTickSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`
- **ctor** `removeEntity(entityReference, RemoveReason.REMOVE)`
- **ctor** `resetAllBlockSensors()`
- **method** `public RoleActivateSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`
- **method** `public RoleDebugSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **ctor** `setReachedTerminalAction(false)`
- **ctor** `setTargetSlotToIgnoreForAvoidance(-2147483648)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(entityReference, tickLength, store)`
- **ctor** `tick(entityReference, tickLength, store)`
- **ctor** `tick(dt)`
- **ctor** `tick(dt)`
- **ctor** `tick(dt)`
- **ctor** `withInitial(java.util.ArrayList::new)`

### class `RoleActivateSystem`

```java
static class RoleActivateSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `BoundingBox boundingBoxComponent`
- `BoundingBox> boundingBoxComponentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `Role role`
- `Role role`

#### Methods / Constructors

- **ctor** `activate()`
- **ctor** `activate()`
- **ctor** `activate()`
- **ctor** `clearOnce()`
- **ctor** `deactivate()`
- **ctor** `getComponent(this.npcComponentType)`
- **ctor** `getComponent(this.modelComponentType)`
- **ctor** `getComponent(this.boundingBoxComponentType)`
- **ctor** `getComponent(this.npcComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `getRole()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `resetAllBlockSensors()`
- **method** `public RoleActivateSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`

### class `PreBehaviourSupportTickSystem`

```java
static class PreBehaviourSupportTickSystem extends SteppableTickingSystem /* */
```

#### Fields

- `Ref[] arrayOfRef`
- `DeathComponent deathComponent`
- `DeathComponent> deathComponentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `int i`
- `MarkedEntitySupport markedEntitySupport`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Player playerComponent`
- `Player> playerComponentType`
- `PlayerSettings playerSettingsComponent`
- `Role role`
- `Ref<EntityStore> targetReference`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clearOnceIfNeeded()`
- **ctor** `for(int i = 0; i < arrayOfRef.length; i++)`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponent(targetReference, this.playerComponentType)`
- **ctor** `getComponent(targetReference, this.deathComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEntityTargets()`
- **ctor** `getMarkedEntitySupport()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `if(deathComponent != null)`
- **ctor** `invalidateCachedHorizontalSpeedMultiplier()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public PreBehaviourSupportTickSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `BehaviourTickSystem`

```java
static class BehaviourTickSystem extends TickingSystem<EntityStore> /* */
```

#### Fields

- `boolean benchmarking`
- `List<Ref<EntityStore>> entities`
- `Frozen> frozenComponentType`
- `int index`
- `boolean isAllNpcFrozen`
- `NewSpawnComponent> newSpawnComponentType`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Role role`
- `long start`
- `StepComponent stepComponent`
- `StepComponent> stepComponentType`
- `float tickLength`
- `World world`

#### Methods / Constructors

- **method** `public BehaviourTickSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType, @Nonnull ComponentType<EntityStore, StepComponent> stepComponentType)`
- **ctor** `catch(NullPointerException|IllegalArgumentException|IllegalStateException e)`
- **ctor** `clear()`
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `for(Ref<EntityStore> entityReference : entities)`
- **ctor** `get()`
- **ctor** `getComponent(entityReference, this.stepComponentType)`
- **ctor** `getComponent(entityReference, this.npcComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getRole()`
- **ctor** `getTickLength()`
- **ctor** `getWorld()`
- **ctor** `if(benchmarking)`
- **ctor** `isAllNPCFrozen()`
- **ctor** `isBenchmarkingRole()`
- **ctor** `nanoTime()`
- **ctor** `removeEntity(entityReference, RemoveReason.REMOVE)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(entityReference, tickLength, store)`
- **ctor** `tick(entityReference, tickLength, store)`

### class `PostBehaviourSupportTickSystem`

```java
static class PostBehaviourSupportTickSystem extends SteppableTickingSystem /* */
```

#### Fields

- `MotionController activeMotionController`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EntitySupport entitySupport`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `Role role`
- `TransformComponent> transformComponentType`

#### Methods / Constructors

- **ctor** `clear(dt)`
- **ctor** `clearDamageData()`
- **ctor** `clearOverrides()`
- **ctor** `getActiveMotionController()`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEntitySupport()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getRole()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public PostBehaviourSupportTickSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`
- **ctor** `setReachedTerminalAction(false)`
- **ctor** `setTargetSlotToIgnoreForAvoidance(-2147483648)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tick(dt)`
- **ctor** `tick(dt)`
- **ctor** `tick(dt)`

### class `RoleDebugSystem`

```java
static class RoleDebugSystem extends SteppableTickingSystem /* */
```

#### Fields

- `RoleDebugDisplay debugDisplay`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Role role`

#### Methods / Constructors

- **ctor** `display(role, index, archetypeChunk, commandBuffer)`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getDebugDisplay()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public RoleDebugSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

