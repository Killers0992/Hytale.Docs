# builtin/hytalegenerator/patterns/Pattern.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/patterns/Pattern.java`

## Types

### class `Pattern`

```java
abstract class Pattern
```

#### Fields

- `return false`
- `VoxelSpace<Material> materialSpace`  
  _public_
- `Vector3i position`  
  _public_
- `SpaceSize space`  
  _final_
- `return space`
- `SpaceSize space`  
  _final_
- `return space`
- `return true`
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull Vector3i position, @Nonnull VoxelSpace<Material> materialSpace, WorkerIndexer.Id workerId)`
- **method** `public Context(@Nonnull Context other)`
- **method** `boolean matches(@Nonnull Context paramContext)`  
  _abstract_
- **method** `boolean matches(@Nonnull Pattern.Context context)`  
  _public_
- **method** `boolean matches(@Nonnull Pattern.Context context)`  
  _public_
- **method** `Pattern noPattern()`  
  _static_
- **method** `SpaceSize readSpace()`  
  _abstract_
- **method** `SpaceSize readSpace()`  
  _public_
- **method** `SpaceSize readSpace()`  
  _public_
- **method** `Pattern yesPattern()`  
  _static_

### class `Context`

```java
static class Context
```

#### Fields

- `VoxelSpace<Material> materialSpace`  
  _public_
- `Vector3i position`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull Vector3i position, @Nonnull VoxelSpace<Material> materialSpace, WorkerIndexer.Id workerId)`
- **method** `public Context(@Nonnull Context other)`

