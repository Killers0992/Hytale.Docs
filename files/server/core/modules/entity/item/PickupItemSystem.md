# server/core/modules/entity/item/PickupItemSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/item/PickupItemSystem.java`

## Types

### class `PickupItemSystem`

```java
public class PickupItemSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `float EYE_HEIGHT_SCALE`  
  _final_
- `return false`
- `float originalLifeTime`
- `PickupItemComponent pickupItemComponent`
- `PickupItemComponent> pickupItemComponentType`
- `Vector3d position`
- `float progress`
- `Query<EntityStore> query`  
  _final_
- `float remainingTime`
- `ModelComponent targetModelComponent`
- `float targetModelEyeHeight`
- `Vector3d targetPosition`
- `Ref<EntityStore> targetRef`
- `TransformComponent targetTransformComponent`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `return true`

#### Methods / Constructors

- **ctor** `assign(target)`
- **ctor** `clone()`
- **ctor** `decreaseLifetime(dt)`
- **ctor** `getComponent(index, this.pickupItemComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(targetRef, this.transformComponentType)`
- **ctor** `getLifeTime()`
- **ctor** `getOriginalLifeTime()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getTargetRef()`
- **ctor** `if(targetModelComponent != null)`
- **ctor** `if(progress >= 1.0F)`
- **method** `public PickupItemSystem(@Nonnull ComponentType<EntityStore, PickupItemComponent> pickupItemComponentType, @Nonnull ComponentType<EntityStore, TransformComponent> transformComponentType)`
- **ctor** `setFinished(true)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `boolean updateMovement(@Nonnull PickupItemComponent pickupItemComponent, @Nonnull Vector3d current, @Nonnull Vector3d target, float dt)`  
  _static_

