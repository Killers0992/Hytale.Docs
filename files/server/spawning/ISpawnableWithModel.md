# server/spawning/ISpawnableWithModel.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/ISpawnableWithModel.java`

## Types

### interface `ISpawnableWithModel`

```java
public interface ISpawnableWithModel extends ISpawnable /* */
```

#### Methods / Constructors

- **method** `Scope createExecutionScope()`
- **method** `Scope createModifierScope(ExecutionContext executionContext)`  
  _default_
- **method** `String getMemoriesCategory(ExecutionContext paramExecutionContext, @Nullable Scope paramScope)`
- **method** `String getMemoriesNameOverride(ExecutionContext paramExecutionContext, @Nullable Scope paramScope)`
- **method** `String getNameTranslationKey(ExecutionContext paramExecutionContext, @Nullable Scope paramScope)`
- **method** `String getSpawnModelName(ExecutionContext paramExecutionContext, Scope paramScope)`
- **method** `new IllegalStateException("Call to createModifierScope not valid for ISpawnableWithModel")`
- **method** `boolean isMemory(ExecutionContext paramExecutionContext, @Nullable Scope paramScope)`
- **method** `void markNeedsReload()`

