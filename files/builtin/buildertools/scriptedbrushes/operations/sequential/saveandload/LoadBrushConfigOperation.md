# builtin/buildertools/scriptedbrushes/operations/sequential/saveandload/LoadBrushConfigOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/saveandload/LoadBrushConfigOperation.java`

## Types

### class `LoadBrushConfigOperation`

```java
public class LoadBrushConfigOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<LoadBrushConfigOperation> CODEC`  
  _final_
- `List<BrushConfig.DataSettingFlags> dataSettingFlagArg`  
  _public_
- `String variableNameArg`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public LoadBrushConfigOperation()`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `of()`
- **ctor** `super("Load Brush Config Snapshot", "Restore a saved brush config snapshot", false)`

