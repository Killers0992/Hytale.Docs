# builtin/buildertools/scriptedbrushes/operations/sequential/LiftOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/LiftOperation.java`

## Types

### class `LiftOperation`

```java
public class LiftOperation extends SequenceBrushOperation
```

#### Fields

- `int blockId`
- `BuilderToolsPlugin.BuilderState builderState`
- `BuilderCodec<LiftOperation> CODEC`  
  _final_
- `int currentBlock`
- `BuilderToolsPlugin.BuilderState.BlocksSampleData data`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getNextBlock()`
- **ctor** `getState(playerComponent, playerRefComponent)`
- **ctor** `if(blockId == 0)`
- **method** `public LiftOperation()`
- **method** `boolean modifyBlocks(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull BrushConfigEditStore edit, int x, int y, int z, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setBlock(x, y, z, blockId)`

