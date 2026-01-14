# builtin/hytalegenerator/newsystem/stages/NStage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/stages/NStage.java`

## Types

### interface `NStage`

```java
public interface NStage
```

#### Fields

- `NBufferBundle.Access.View> bufferAccess`
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull Map<NBufferType, NBufferBundle.Access.View> bufferAccess, @Nonnull WorkerIndexer.Id workerId)`
- **method** `Bounds3i> getInputTypesAndBounds_bufferGrid()`
- **method** `String getName()`
- **method** `List<NBufferType> getOutputTypes()`
- **method** `void run(@Nonnull Context paramContext)`

### class `Context`

```java
final class Context
```

#### Fields

- `NBufferBundle.Access.View> bufferAccess`
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull Map<NBufferType, NBufferBundle.Access.View> bufferAccess, @Nonnull WorkerIndexer.Id workerId)`

