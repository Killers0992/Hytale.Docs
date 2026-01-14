# builtin/hytalegenerator/tintproviders/TintProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/tintproviders/TintProvider.java`

## Types

### class `TintProvider`

```java
abstract class TintProvider
```

#### Fields

- `int DEFAULT_TINT`  
  _final_
- `boolean hasValue`  
  _final_
- `Vector3i position`  
  _public_
- `int tint`  
  _final_
- `Result WITHOUT_VALUE`  
  _final_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `new ConstantTintProvider(DEFAULT_TINT)`
- **method** `public Context(@Nonnull Vector3i position, WorkerIndexer.Id workerId)`
- **method** `public Context(@Nonnull Context other)`
- **method** `Result getValue(@Nonnull Context paramContext)`  
  _abstract_
- **method** `TintProvider noTintProvider()`  
  _static_
- **method** `new Result()`
- **method** `public Result(int tint)`
- **method** `public Result()`

### class `Result`

```java
static class Result
```

#### Fields

- `boolean hasValue`  
  _final_
- `int tint`  
  _final_
- `Result WITHOUT_VALUE`  
  _final_

#### Methods / Constructors

- **method** `new Result()`
- **method** `public Result(int tint)`
- **method** `public Result()`

### class `Context`

```java
static class Context
```

#### Fields

- `Vector3i position`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull Vector3i position, WorkerIndexer.Id workerId)`
- **method** `public Context(@Nonnull Context other)`

