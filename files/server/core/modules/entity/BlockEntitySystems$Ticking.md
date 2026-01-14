# server/core/modules/entity/BlockEntitySystems$Ticking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/BlockEntitySystems$Ticking.java`

## Types

### class `Ticking`

```java
public class Ticking extends EntityTickingSystem<EntityStore> /* */ implements DisableProcessingAssert /* */ implements DisableProcessingAssert /* */
```

#### Fields

- `Archetype<EntityStore> archetype`  
  _final_
- `BlockEntity blockEntityComponent`
- `BlockEntity> blockEntityComponentType`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `Velocity velocityComponent`

#### Methods / Constructors

- **ctor** `catch(Throwable throwable)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.blockEntityComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `log("Exception while ticking entity. Removing entity %s", blockEntityComponent)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(@Nonnull ComponentType<EntityStore, BlockEntity> blockEntityComponentType)`

