# server/flock/corecomponents/BodyMotionFlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/corecomponents/BodyMotionFlock.java`

## Types

### class `BodyMotionFlock`

```java
public class BodyMotionFlock extends BodyMotionBase
```

#### Fields

- `Vector3d componentSelector`
- `EntityGroup> ENTITY_GROUP_COMPONENT_TYPE`
- `EntityGroup entityGroup`
- `return false`
- `return false`
- `FlockMembership> FLOCK_MEMBERSHIP_COMPONENT_TYPE`
- `FlockMembership flockMembership`
- `Ref<EntityStore> flockReference`
- `GroupSteeringAccumulator groupSteeringAccumulator`  
  _final_
- `Ref<EntityStore> leaderRef`
- `TransformComponent leaderTransformComponent`
- `TransformComponent parentEntityTransformComponent`
- `Vector3d position`
- `Vector3d sumOfDistances`
- `Vector3d sumOfPositions`
- `Vector3d sumOfVelocities`
- `Vector3d toLeader`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `return true`
- `double weightCohesion`
- `double weightSeparation`

#### Methods / Constructors

- **ctor** `add(toLeader)`
- **ctor** `assign(0.0D)`
- **ctor** `assign(0.0D)`
- **ctor** `assign(0.0D)`
- **ctor** `begin(ref, componentAccessor)`
- **method** `public BodyMotionFlock(@Nonnull BuilderBodyMotionFlock builderBodyMotionFlock)`
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `end()`
- **ctor** `getComponent(ref, FLOCK_MEMBERSHIP_COMPONENT_TYPE)`
- **ctor** `getComponent(flockReference, ENTITY_GROUP_COMPONENT_TYPE)`
- **ctor** `getComponent(leaderRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentSelector()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getLeaderRef()`
- **ctor** `getPosition()`
- **ctor** `getSumOfDistances()`
- **ctor** `getSumOfPositions()`
- **ctor** `getSumOfVelocities()`
- **method** `new GroupSteeringAccumulator()`
- **ctor** `normalize()`
- **ctor** `scale(componentSelector)`
- **ctor** `scale(weightCohesion)`
- **ctor** `scale(-weightSeparation)`
- **ctor** `scale(componentSelector)`
- **ctor** `scale(0.5D)`
- **ctor** `setComponentSelector(componentSelector)`
- **ctor** `setTranslation(sumOfPositions)`

