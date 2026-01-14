# builtin/path/waypoint/IPrefabPathWaypoint.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/waypoint/IPrefabPathWaypoint.java`
- **Package:** `com.hypixel.hytale.builtin.path.waypoint`

## Imports

- `com.hypixel.hytale.component.ComponentAccessor`
- `com.hypixel.hytale.server.core.universe.world.path.IPath`
- `com.hypixel.hytale.server.core.universe.world.path.IPathWaypoint`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `java.util.UUID`
- `javax.annotation.Nonnull`

## Types

### interface `IPrefabPathWaypoint`

```java
public interface IPrefabPathWaypoint extends IPathWaypoint
```

#### Methods / Constructors

- **method** `IPath<IPrefabPathWaypoint> getParentPath()`
- **method** `void initialise(@Nonnull UUID paramUUID, @Nonnull String paramString, int paramInt1, double paramDouble, float paramFloat, int paramInt2, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `void onReplaced()`

