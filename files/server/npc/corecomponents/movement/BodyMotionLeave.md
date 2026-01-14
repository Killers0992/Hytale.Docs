# server/npc/corecomponents/movement/BodyMotionLeave.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/BodyMotionLeave.java`

## Types

### class `BodyMotionLeave`

```java
public class BodyMotionLeave extends BodyMotionFindBase<AStarBase> /* */
```

#### Fields

- `double distance`
- `double distanceSquared`  
  _final_

#### Methods / Constructors

- **method** `public BodyMotionLeave(@Nonnull BuilderBodyMotionLeave builderMotionLeave, @Nonnull BuilderSupport support)`
- **ctor** `buildFurthestPath()`
- **method** `float estimateToGoal(AStarBase aStarBase, Vector3d fromPosition, MotionController motionController)`  
  _public_
- **method** `void findBestPath(@Nonnull AStarBase aStarBase, MotionController controller)`  
  _public_
- **ctor** `getDistance(support)`
- **method** `boolean isGoalReached(Ref<EntityStore> ref, @Nonnull MotionController controller, Vector3d position, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean isGoalReached(Ref<EntityStore> ref, @Nonnull AStarBase aStarBase, @Nonnull AStarNode aStarNode, @Nonnull MotionController controller, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_

