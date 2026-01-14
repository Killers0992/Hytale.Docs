# server/worldgen/cache/UniquePrefabCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cache/UniquePrefabCache.java`

## Types

### class `UniquePrefabCache`

```java
public class UniquePrefabCache
```

#### Fields

- `UniquePrefabContainer.UniquePrefabEntry[]> cache`

#### Methods / Constructors

- **ctor** `catch(Exception e)`
- **method** `new Error("Failed to receive UniquePrefabEntry for " + seed, e)`
- **method** `UniquePrefabContainer.UniquePrefabEntry[] get(int seed)`  
  _public_
- **method** `UniquePrefabContainer.UniquePrefabEntry[] get(int param1Int)`
- **ctor** `requireNonNull(function)`
- **method** `new SizedTimeoutCache(expireAfterSeconds, TimeUnit.SECONDS, maxSize, function::get, null)`
- **method** `public UniquePrefabCache(@Nonnull UniquePrefabFunction function, int maxSize, long expireAfterSeconds)`

### interface `UniquePrefabFunction`

```java
static interface UniquePrefabFunction
```

#### Methods / Constructors

- **method** `UniquePrefabContainer.UniquePrefabEntry[] get(int param1Int)`

