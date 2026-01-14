# server/core/modules/entity/system/RotateObjectSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/RotateObjectSystem.java`

## Types

### class `RotateObjectSystem`

```java
public class RotateObjectSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `RotateObjectComponent rotateObjectComponent`
- `RotateObjectComponent> rotateObjectComponentType`
- `Vector3f rotation`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`

#### Methods / Constructors

- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.rotateObjectComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRotation()`
- **method** `public RotateObjectSystem(@Nonnull ComponentType<EntityStore, TransformComponent> transformComponentType, @Nonnull ComponentType<EntityStore, RotateObjectComponent> rotateObjectComponentType)`
- **ctor** `setRotation(rotation)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

