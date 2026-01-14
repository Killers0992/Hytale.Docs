# server/npc/systems/RoleSystems$RoleDebugSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/RoleSystems$RoleDebugSystem.java`

## Types

### class `RoleDebugSystem`

```java
public class RoleDebugSystem extends SteppableTickingSystem /* */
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

