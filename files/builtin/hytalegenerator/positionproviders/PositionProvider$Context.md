# builtin/hytalegenerator/positionproviders/PositionProvider$Context.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/positionproviders/PositionProvider$Context.java`

## Types

### class `Context`

```java
public class Context
```

#### Fields

- `Vector3d anchor`  
  _public_
- `Consumer<Vector3d> consumer`  
  _public_
- `Consumer<Vector3d> EMPTY_CONSUMER`  
  _final_
- `Vector3d maxExclusive`  
  _public_
- `Vector3d minInclusive`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context()`
- **method** `public Context(@Nonnull Vector3d minInclusive, @Nonnull Vector3d maxExclusive, @Nonnull Consumer<Vector3d> consumer, @Nullable Vector3d anchor, WorkerIndexer.Id workerId)`
- **method** `public Context(@Nonnull Context other)`

