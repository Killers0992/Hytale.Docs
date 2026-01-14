# builtin/buildertools/scriptedbrushes/operations/sequential/saveandload/SaveIndexOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/saveandload/SaveIndexOperation.java`

## Types

### class `SaveIndexOperation`

```java
public class SaveIndexOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<SaveIndexOperation> CODEC`  
  _final_
- `String variableNameArg`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void preExecutionModifyBrushConfig(@Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, int operationIndex)`  
  _public_
- **method** `public SaveIndexOperation()`
- **ctor** `storeOperatingIndex(this.variableNameArg, operationIndex)`
- **ctor** `super("Store Current Operation Index", "Mark this spot in the stack in order to loop or jump to it", false)`

