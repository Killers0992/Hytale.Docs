# builtin/npccombatactionevaluator/memory/TargetMemorySystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/memory/TargetMemorySystems.java`

## Types

### class `TargetMemorySystems`

```java
public class TargetMemorySystems
```

#### Fields

- `Ref<EntityStore> closestHostileRef`
- `HytaleLogger.Api context`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `return false`
- `return false`
- `String FRIENDLY`  
  _final_
- `List<Ref<EntityStore>> friendlyList`
- `Int2FloatOpenHashMap friendlyMap`
- `String HOSTILE`  
  _final_
- `List<Ref<EntityStore>> hostileList`
- `Int2FloatOpenHashMap hostileMap`
- `int i`
- `HytaleLogger LOGGER`  
  _final_
- `Ref<EntityStore> ref`
- `TargetMemory targetMemoryComponent`
- `TargetMemory> targetMemoryComponentType`
- `Player targetPlayerComponent`
- `float timeRemaining`

#### Methods / Constructors

- **ctor** `at(Level.FINEST)`
- **ctor** `forEnclosingClass()`
- **ctor** `get(i)`
- **ctor** `getClosestHostile()`
- **ctor** `getComponent(index, this.targetMemoryComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getKnownFriendlies()`
- **ctor** `getKnownFriendliesList()`
- **ctor** `getKnownHostiles()`
- **ctor** `getKnownHostilesList()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(timeRemaining <= 0.0F)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isValidTarget(@Nonnull Ref<EntityStore> targetRef, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **ctor** `iterateMemory(dt, index, archetypeChunk, commandBuffer, hostileList, hostileMap, "hostile")`
- **ctor** `iterateMemory(dt, index, archetypeChunk, commandBuffer, friendlyList, friendlyMap, "friendly")`
- **method** `void iterateMemory(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull List<Ref<EntityStore>> targetsList, @Nonnull Int2FloatOpenHashMap targetsMap, @Nonnull String type)`  
  _static_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `remove(targetIndex)`
- **ctor** `removeEntry(index, archetypeChunk, i, ref, targetsList, targetsMap, type)`
- **ctor** `removeEntry(index, archetypeChunk, i, ref, targetsList, targetsMap, type)`
- **method** `void removeEntry(int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int targetIndex, @Nonnull Ref<EntityStore> targetRef, @Nonnull List<Ref<EntityStore>> targetsList, @Nonnull Int2FloatOpenHashMap targetsMap, @Nonnull String type)`  
  _static_
- **ctor** `setClosestHostile(null)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(@Nonnull ComponentType<EntityStore, TargetMemory> targetMemoryComponentType)`

### class `Ticking`

```java
static class Ticking extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Ref<EntityStore> closestHostileRef`
- `HytaleLogger.Api context`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `return false`
- `return false`
- `String FRIENDLY`  
  _final_
- `List<Ref<EntityStore>> friendlyList`
- `Int2FloatOpenHashMap friendlyMap`
- `String HOSTILE`  
  _final_
- `List<Ref<EntityStore>> hostileList`
- `Int2FloatOpenHashMap hostileMap`
- `int i`
- `Ref<EntityStore> ref`
- `TargetMemory targetMemoryComponent`
- `TargetMemory> targetMemoryComponentType`
- `Player targetPlayerComponent`
- `float timeRemaining`

#### Methods / Constructors

- **ctor** `at(Level.FINEST)`
- **ctor** `get(i)`
- **ctor** `getClosestHostile()`
- **ctor** `getComponent(index, this.targetMemoryComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getKnownFriendlies()`
- **ctor** `getKnownFriendliesList()`
- **ctor** `getKnownHostiles()`
- **ctor** `getKnownHostilesList()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(timeRemaining <= 0.0F)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isValidTarget(@Nonnull Ref<EntityStore> targetRef, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **ctor** `iterateMemory(dt, index, archetypeChunk, commandBuffer, hostileList, hostileMap, "hostile")`
- **ctor** `iterateMemory(dt, index, archetypeChunk, commandBuffer, friendlyList, friendlyMap, "friendly")`
- **method** `void iterateMemory(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull List<Ref<EntityStore>> targetsList, @Nonnull Int2FloatOpenHashMap targetsMap, @Nonnull String type)`  
  _static_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `remove(targetIndex)`
- **ctor** `removeEntry(index, archetypeChunk, i, ref, targetsList, targetsMap, type)`
- **ctor** `removeEntry(index, archetypeChunk, i, ref, targetsList, targetsMap, type)`
- **method** `void removeEntry(int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int targetIndex, @Nonnull Ref<EntityStore> targetRef, @Nonnull List<Ref<EntityStore>> targetsList, @Nonnull Int2FloatOpenHashMap targetsMap, @Nonnull String type)`  
  _static_
- **ctor** `setClosestHostile(null)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(@Nonnull ComponentType<EntityStore, TargetMemory> targetMemoryComponentType)`

