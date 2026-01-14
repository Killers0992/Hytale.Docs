# builtin/hytalegenerator/environmentproviders/EnvironmentProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/environmentproviders/EnvironmentProvider.java`

## Types

### class `EnvironmentProvider`

```java
abstract class EnvironmentProvider
```

#### Fields

- `Vector3i position`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `new ConstantEnvironmentProvider(0)`
- **method** `public Context(@Nonnull Vector3i position, WorkerIndexer.Id workerId)`
- **method** `public Context(@Nonnull Context other)`
- **method** `int getValue(@Nonnull Context paramContext)`  
  _abstract_
- **method** `EnvironmentProvider noEnvironmentProvider()`  
  _static_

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

