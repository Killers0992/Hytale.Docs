# builtin/buildertools/scriptedbrushes/operations/system/SequenceBrushOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/system/SequenceBrushOperation.java`

## Types

### class `SequenceBrushOperation`

```java
abstract class SequenceBrushOperation extends BrushOperation
```

#### Fields

- `boolean doesOperateOnBlocks`  
  _final_
- `return false`

#### Methods / Constructors

- **method** `void beginIterationIndex(int iterationIndex)`  
  _public_
- **method** `boolean doesOperateOnBlocks()`  
  _public_
- **method** `int getNumModifyBlockIterations()`  
  _public_
- **method** `boolean modifyBlocks(Ref<EntityStore> ref, BrushConfig brushConfig, BrushConfigCommandExecutor brushConfigCommandExecutor, BrushConfigEditStore edit, int x, int y, int z, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `public SequenceBrushOperation(String name, String description, boolean doesOperateOnBlocks)`
- **ctor** `super(name, description)`

