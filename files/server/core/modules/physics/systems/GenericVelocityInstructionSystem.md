# server/core/modules/physics/systems/GenericVelocityInstructionSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/systems/GenericVelocityInstructionSystem.java`

## Types

### class `GenericVelocityInstructionSystem`

```java
public class GenericVelocityInstructionSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Velocity velocityComponent`

#### Methods / Constructors

- **ctor** `clear()`
- **method** `public GenericVelocityInstructionSystem()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

