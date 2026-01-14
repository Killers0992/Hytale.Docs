# server/core/modules/entity/system/ModelSystems$UpdateCrouchingBoundingBox.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/ModelSystems$UpdateCrouchingBoundingBox.java`

## Types

### class `UpdateCrouchingBoundingBox`

```java
public class UpdateCrouchingBoundingBox extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `BoundingBox boundingBox`
- `BoundingBox> boundingBoxComponentType`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `Model model`
- `ModelComponent> modelComponentType`
- `MovementStatesComponent movementStates`
- `MovementStatesComponent> movementStatesComponentType`
- `MovementStates newMovementStates`
- `Query<EntityStore> query`  
  _final_
- `MovementStates sentMovementStates`

#### Methods / Constructors

- **ctor** `getComponent(index, this.movementStatesComponentType)`
- **ctor** `getComponent(index, this.boundingBoxComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getModel()`
- **ctor** `getMovementStates()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSentMovementStates()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `updateBoundingBox(model, boundingBox, newMovementStates)`

