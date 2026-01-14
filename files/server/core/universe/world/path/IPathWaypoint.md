# server/core/universe/world/path/IPathWaypoint.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/path/IPathWaypoint.java`
- **Package:** `com.hypixel.hytale.server.core.universe.world.path`

## Imports

- `com.hypixel.hytale.component.ComponentAccessor`
- `com.hypixel.hytale.math.vector.Vector3d`
- `com.hypixel.hytale.math.vector.Vector3f`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `javax.annotation.Nonnull`

## Types

### interface `IPathWaypoint`

```java
public interface IPathWaypoint
```

#### Methods / Constructors

- **method** `float getObservationAngle()`
- **method** `int getOrder()`
- **method** `double getPauseTime()`
- **method** `Vector3d getWaypointPosition(@Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `Vector3f getWaypointRotation(@Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`

