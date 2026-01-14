# server/core/asset/monitor/AssetMonitorHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/monitor/AssetMonitorHandler.java`
- **Package:** `com.hypixel.hytale.server.core.asset.monitor`

## Imports

- `java.nio.file.Path`
- `java.util.function.BiPredicate`
- `java.util.function.Consumer`
- `java.util.Map`

## Types

### interface `AssetMonitorHandler`

```java
public interface AssetMonitorHandler extends BiPredicate<Path, EventKind>, Consumer<Map<Path, EventKind>>
```

#### Methods / Constructors

- **method** `Object getKey()`

