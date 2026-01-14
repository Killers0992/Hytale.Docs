# builtin/buildertools/scriptedbrushes/operations/sequential/saveandload/SaveBrushConfigOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/saveandload/SaveBrushConfigOperation.java`

## Types

### class `SaveBrushConfigOperation`

```java
public class SaveBrushConfigOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<SaveBrushConfigOperation> CODEC`  
  _final_
- `String variableNameArg`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `public SaveBrushConfigOperation()`
- **ctor** `storeBrushConfigSnapshot(this.variableNameArg)`
- **ctor** `super("Save Brush Config Snapshot", "Save a snapshot of the current brush config in order to restore it later", false)`

