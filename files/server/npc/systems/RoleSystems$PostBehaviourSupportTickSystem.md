# server/npc/systems/RoleSystems$PostBehaviourSupportTickSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/RoleSystems$PostBehaviourSupportTickSystem.java`

## Types

### class `PostBehaviourSupportTickSystem`

```java
public class PostBehaviourSupportTickSystem extends SteppableTickingSystem /* */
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

