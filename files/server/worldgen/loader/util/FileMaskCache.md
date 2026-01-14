# server/worldgen/loader/util/FileMaskCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/util/FileMaskCache.java`

## Types

### class `FileMaskCache`

```java
public class FileMaskCache
```

#### Fields

- `T> fileCache`
- `JsonElement> fileElements`

#### Methods / Constructors

- **method** `JsonElement cachedFile(String filename, @Nonnull Function<String, JsonElement> function)`  
  _public_
- **ctor** `computeIfAbsent(filename, function)`
- **ctor** `get(filename)`
- **method** `T getIfPresentFileMask(String filename)`  
  _public_
- **ctor** `put(filename, value)`
- **method** `void putFileMask(String filename, T value)`  
  _public_

