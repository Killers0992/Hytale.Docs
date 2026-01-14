# server/npc/systems/TimerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/TimerSystem.java`

## Types

### class `TimerSystem`

```java
public class TimerSystem extends SteppableTickingSystem /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Timers timersComponent`
- `Timers> timersComponentType`

#### Methods / Constructors

- **ctor** `getComponent(index, this.timersComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tick(dt)`
- **method** `public TimerSystem(@Nonnull ComponentType<EntityStore, Timers> timersComponentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`

