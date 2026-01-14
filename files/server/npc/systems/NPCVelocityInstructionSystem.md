# server/npc/systems/NPCVelocityInstructionSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/NPCVelocityInstructionSystem.java`

## Types

### class `NPCVelocityInstructionSystem`

```java
public class NPCVelocityInstructionSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `NPCEntity npcComponent`
- `Role npcRole`
- `Query<EntityStore> query`  
  _final_
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `Vector3d velocity`
- `Velocity velocityComponent`
- `VelocityConfig velocityConfig`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `getConfig()`
- **ctor** `getConfig()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `getVelocity()`
- **ctor** `getVelocity()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(DebugUtils.DISPLAY_FORCES)`
- **ctor** `if(DebugUtils.DISPLAY_FORCES)`
- **method** `public NPCVelocityInstructionSystem()`
- **ctor** `processAddVelocityInstruction(velocity, velocityConfig)`
- **ctor** `processSetVelocityInstruction(velocity, velocityConfig)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

