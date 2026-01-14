# assetstore/iterator/CircularDependencyException.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/iterator/CircularDependencyException.java`

## Types

### class `CircularDependencyException`

```java
public class CircularDependencyException extends RuntimeException
```

#### Fields

- `?> otherStore`
- `StringBuilder sb`

#### Methods / Constructors

- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **method** `public CircularDependencyException(@Nonnull Collection<AssetStore<?, ?, ?>> values, @Nonnull AssetStoreIterator iterator)`
- **ctor** `for(AssetStore<?, ?, ?> store : values)`
- **ctor** `getAssetStore(aClass)`
- **method** `String makeMessage(@Nonnull Collection<AssetStore<?, ?, ?>> values, @Nonnull AssetStoreIterator iterator)`  
  _static_
- **ctor** `toString()`

