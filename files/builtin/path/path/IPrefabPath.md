# builtin/path/path/IPrefabPath.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/path/IPrefabPath.java`
- **Package:** `com.hypixel.hytale.builtin.path.path`

## Imports

- `com.hypixel.hytale.builtin.path.waypoint.IPrefabPathWaypoint`
- `com.hypixel.hytale.component.ComponentAccessor`
- `com.hypixel.hytale.math.vector.Vector3d`
- `com.hypixel.hytale.server.core.universe.world.path.IPath`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `javax.annotation.Nonnull`

## Types

### interface `IPrefabPath`

```java
public interface IPrefabPath extends IPath<IPrefabPathWaypoint>
```

#### Methods / Constructors

- **method** `void addLoadedWaypoint(@Nonnull IPrefabPathWaypoint paramIPrefabPathWaypoint, int paramInt1, int paramInt2, int paramInt3)`
- **method** `void compact(int paramInt)`
- **method** `Vector3d getNearestWaypointPosition(@Nonnull Vector3d paramVector3d, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `int getWorldGenId()`
- **method** `boolean hasLoadedWaypoints()`
- **method** `boolean isFullyLoaded()`
- **method** `int loadedWaypointCount()`
- **method** `void mergeInto(@Nonnull IPrefabPath paramIPrefabPath, int paramInt, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `short registerNewWaypoint(@Nonnull IPrefabPathWaypoint paramIPrefabPathWaypoint, int paramInt)`
- **method** `void registerNewWaypointAt(int paramInt1, @Nonnull IPrefabPathWaypoint paramIPrefabPathWaypoint, int paramInt2)`
- **method** `void removeWaypoint(int paramInt1, int paramInt2)`
- **method** `void unloadWaypoint(int paramInt)`

