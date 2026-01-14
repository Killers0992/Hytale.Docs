# builtin/ambience/systems/AmbientEmitterSystems$Ticking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/ambience/systems/AmbientEmitterSystems$Ticking.java`

## Types

### class `Ticking`

```java
public class Ticking extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `AmbientEmitterComponent emitter`
- `TransformComponent ownedEmitterTransform`
- `Query<EntityStore> query`  
  _final_
- `TransformComponent transform`

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

