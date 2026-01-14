# builtin/hytalegenerator/scanners/Scanner.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/scanners/Scanner.java`

## Types

### class `Scanner`

```java
abstract class Scanner
```

#### Fields

- `VoxelSpace<Material> materialSpace`  
  _public_
- `Pattern pattern`  
  _public_
- `Vector3i position`  
  _public_
- `SpaceSize space`  
  _final_
- `return space`
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull Vector3i position, @Nonnull Pattern pattern, @Nonnull VoxelSpace<Material> materialSpace, @Nonnull WorkerIndexer.Id workerId)`
- **method** `public Context(@Nonnull Context other)`
- **ctor** `emptyList()`
- **method** `Scanner noScanner()`  
  _static_
- **method** `SpaceSize readSpaceWith(@Nonnull Pattern pattern)`  
  _public_
- **method** `List<Vector3i> scan(@Nonnull Context paramContext)`  
  _abstract_
- **method** `List<Vector3i> scan(@Nonnull Scanner.Context context)`  
  _public_
- **method** `SpaceSize scanSpace()`  
  _abstract_
- **method** `SpaceSize scanSpace()`  
  _public_

### class `Context`

```java
static class Context
```

#### Fields

- `VoxelSpace<Material> materialSpace`  
  _public_
- `Pattern pattern`  
  _public_
- `Vector3i position`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull Vector3i position, @Nonnull Pattern pattern, @Nonnull VoxelSpace<Material> materialSpace, @Nonnull WorkerIndexer.Id workerId)`
- **method** `public Context(@Nonnull Context other)`

