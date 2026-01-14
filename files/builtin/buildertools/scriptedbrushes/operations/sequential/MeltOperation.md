# builtin/buildertools/scriptedbrushes/operations/sequential/MeltOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/MeltOperation.java`

## Types

### class `MeltOperation`

```java
public class MeltOperation extends SequenceBrushOperation
```

#### Fields

- `BuilderToolsPlugin.BuilderState builderState`
- `BuilderCodec<MeltOperation> CODEC`  
  _final_
- `int currentBlock`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getState(playerComponent, playerRefComponent)`
- **method** `public MeltOperation()`
- **method** `boolean modifyBlocks(@Nonnull Ref<EntityStore> ref, BrushConfig brushConfig, BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull BrushConfigEditStore edit, int x, int y, int z, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setMaterial(x, y, z, Material.EMPTY)`
- **ctor** `setMaterial(x, y, z, Material.EMPTY)`
- **ctor** `super("Melt", "Remove the top layer of blocks in the brush editing area", true)`

