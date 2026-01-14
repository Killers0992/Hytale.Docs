# server/npc/navigation/AStarEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/navigation/AStarEvaluator.java`
- **Package:** `com.hypixel.hytale.server.npc.navigation`

## Imports

- `com.hypixel.hytale.component.ComponentAccessor`
- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.math.vector.Vector3d`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `com.hypixel.hytale.server.npc.movement.controllers.MotionController`

## Types

### interface `AStarEvaluator`

```java
public interface AStarEvaluator
```

#### Methods / Constructors

- **method** `float estimateToGoal(AStarBase paramAStarBase, Vector3d paramVector3d, MotionController paramMotionController)`
- **method** `boolean isGoalReached(Ref<EntityStore> paramRef, AStarBase paramAStarBase, AStarNode paramAStarNode, MotionController paramMotionController, ComponentAccessor<EntityStore> paramComponentAccessor)`

