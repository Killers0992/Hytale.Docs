# server/npc/sensorinfo/IPositionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/sensorinfo/IPositionProvider.java`
- **Package:** `com.hypixel.hytale.server.npc.sensorinfo`

## Imports

- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.math.vector.Vector3d`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `javax.annotation.Nullable`

## Types

### interface `IPositionProvider`

```java
public interface IPositionProvider
```

#### Methods / Constructors

- **method** `void clear()`
- **method** `Ref<EntityStore> getTarget()`
- **method** `double getX()`
- **method** `double getY()`
- **method** `double getZ()`
- **method** `boolean hasPosition()`
- **method** `boolean providePosition(Vector3d paramVector3d)`

