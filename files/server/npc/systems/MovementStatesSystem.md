# server/npc/systems/MovementStatesSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/MovementStatesSystem.java`

## Types

### class `MovementStatesSystem`

```java
public class MovementStatesSystem extends SteppableTickingSystem /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `return false`
- `MovementStatesComponent movementStatesComponent`
- `MovementStatesComponent> movementStatesComponentType`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `Velocity velocityComponent`
- `Velocity> velocityComponentType`

#### Methods / Constructors

- **ctor** `catch(Exception e)`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponent(index, this.velocityComponentType)`
- **ctor** `getComponent(index, this.movementStatesComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public MovementStatesSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType, @Nonnull ComponentType<EntityStore, Velocity> velocityComponentType, @Nonnull ComponentType<EntityStore, MovementStatesComponent> movementStatesComponentType)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

