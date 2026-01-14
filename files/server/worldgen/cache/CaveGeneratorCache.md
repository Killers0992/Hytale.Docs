# server/worldgen/cache/CaveGeneratorCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cache/CaveGeneratorCache.java`

## Types

### class `CaveGeneratorCache`

```java
public class CaveGeneratorCache extends ExtendedCoordinateCache<CaveType, Cave> /* */
```

#### Methods / Constructors

- **method** `public CaveGeneratorCache(@Nonnull CaveFunction caveFunction, int maxSize, long expireAfterSeconds)`
- **method** `Cave compute(CaveType param1CaveType, int param1Int1, int param1Int2, int param1Int3)`
- **method** `ExtendedCoordinateCache.ExtendedCoordinateKey<CaveType> localKey()`  
  _protected_
- **ctor** `super(caveFunction::compute, null, maxSize, expireAfterSeconds)`

### interface `CaveFunction`

```java
static interface CaveFunction
```

#### Methods / Constructors

- **method** `Cave compute(CaveType param1CaveType, int param1Int1, int param1Int2, int param1Int3)`

