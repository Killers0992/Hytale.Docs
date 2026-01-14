# server/npc/corecomponents/movement/BodyMotionLand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/BodyMotionLand.java`

## Types

### class `BodyMotionLand`

```java
public class BodyMotionLand extends BodyMotionFind /* */
```

#### Fields

- `MotionController activeMotionController`
- `double differenceY`
- `return false`
- `return false`
- `return false`
- `double goalLenience`  
  _final_
- `double goalLenienceSquared`  
  _final_
- `NPCEntity npcComponent`
- `boolean result`
- `return result`
- `TransformComponent transformComponent`
- `double waypointDistanceSquared`

#### Methods / Constructors

- **method** `public BodyMotionLand(@Nonnull BuilderBodyMotionLand builderMotionLand, @Nonnull BuilderSupport support)`
- **method** `boolean canComputeMotion(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider positionProvider, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider infoProvider, double dt, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `computeSteering(ref, role, infoProvider, dt, desiredSteering, componentAccessor)`
- **ctor** `getActiveMotionController()`
- **ctor** `getGoalLenience(support)`
- **method** `boolean isGoalReached(@Nonnull Ref<EntityStore> ref, @Nonnull MotionController motionController, @Nonnull Vector3d position, @Nonnull Vector3d targetPosition, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `setActiveMotionController(ref, npcComponent, "Walk", componentAccessor)`
- **ctor** `waypointDistanceSquared(position, targetPosition)`

