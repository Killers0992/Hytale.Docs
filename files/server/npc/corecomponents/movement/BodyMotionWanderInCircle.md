# server/npc/corecomponents/movement/BodyMotionWanderInCircle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/BodyMotionWanderInCircle.java`

## Types

### class `BodyMotionWanderInCircle`

```java
public class BodyMotionWanderInCircle extends BodyMotionWanderBase
```

#### Fields

- `MotionController activeMotionController`
- `double d1`
- `double d2`
- `double endDist2`
- `EntityGroup entityGroupComponent`
- `Vector3d entityPosition`
- `TransformComponent entityTransformComponent`
- `boolean flock`  
  _final_
- `Ref<EntityStore> flockReference`
- `Vector3d leaderPosition`
- `Ref<EntityStore> leaderRef`
- `TransformComponent leaderTransformComponent`
- `return moveDist`
- `return moveDist`
- `Vector3d n`
- `NPCEntity npcComponent`
- `double r2`
- `double radius`  
  _final_
- `Vector3d referencePoint`  
  _final_
- `Vector3d referencePoint`
- `double startDist2`
- `boolean useSphere`  
  _final_
- `World world`

#### Methods / Constructors

- **ctor** `assign(entityPosition)`
- **method** `public BodyMotionWanderInCircle(@Nonnull BuilderBodyMotionWanderInCircle builder, @Nonnull BuilderSupport builderSupport)`
- **method** `double constrainMove(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull Vector3d probePosition, @Nonnull Vector3d targetPosition, double moveDist, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `getActiveMotionController()`
- **ctor** `getFlockReference(ref, componentAccessor)`
- **ctor** `getLeaderRef()`
- **ctor** `getLeashPoint()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getRadius(builderSupport)`
- **ctor** `getReferencePoint(ref, componentAccessor)`
- **method** `Vector3d getReferencePoint(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `getWorld()`
- **ctor** `getWorldNormal()`
- **ctor** `if(this.useSphere)`
- **ctor** `if(d2 >= r2)`
- **ctor** `if(endDist2 <= r2)`
- **ctor** `if(startDist2 >= r2)`
- **ctor** `if(this.flock)`
- **ctor** `if(flockReference != null)`
- **ctor** `isFlock()`
- **ctor** `isUseSphere()`
- **method** `new Vector3d()`
- **ctor** `waypointDistanceSquared(targetPosition, referencePoint)`
- **ctor** `waypointDistanceSquared(probePosition, referencePoint)`

