# builtin/hytalegenerator/positionproviders/PositionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/positionproviders/PositionProvider.java`

## Types

### class `PositionProvider`

```java
abstract class PositionProvider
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
- **method** `PositionProvider noPositionProvider()`  
  _static_
- **method** `new PositionProvider()`
- **method** `void positionsIn(@Nonnull Context paramContext)`  
  _abstract_
- **method** `void positionsIn(@Nonnull PositionProvider.Context context)`  
  _public_

### class `Context`

```java
static class Context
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

