# builtin/teleport/TeleportPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/TeleportPlugin.java`

## Types

### class `TeleportPlugin`

```java
public class TeleportPlugin extends JavaPlugin
```

### class `WarpComponent`

```java
final class WarpComponent extends Record implements Component<EntityStore>
```

### class `WarpMarkerProvider`

```java
static class WarpMarkerProvider implements WorldMapManager.MarkerProvider /* */
```

#### Fields

- `WarpMarkerProvider INSTANCE`  
  _final_
- `Warp> warps`

#### Methods / Constructors

- **ctor** `getWarps()`
- **method** `void update(@Nonnull World world, @Nonnull GameplayConfig gameplayConfig, @Nonnull WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_
- **method** `new WarpMarkerProvider()`

