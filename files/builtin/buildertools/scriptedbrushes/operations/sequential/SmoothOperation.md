# builtin/buildertools/scriptedbrushes/operations/sequential/SmoothOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/SmoothOperation.java`

## Types

### class `SmoothOperation`

```java
public class SmoothOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<SmoothOperation> CODEC`  
  _final_
- `int currentBlock`
- `BuilderToolsPlugin.BuilderState.BlocksSampleData data`
- `int smoothRadius`  
  _private_
- `int smoothRange`
- `Integer smoothStrength`  
  _public_
- `int smoothVolume`  
  _private_
- `int strength`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlockSampledataIncludingPreviousStages(x, y, z, 2)`
- **ctor** `if(currentBlock != data.mainBlock && data.mainBlockCount > this.smoothVolume * 0.5F)`
- **ctor** `intValue()`
- **ctor** `min(strength, 4)`
- **method** `boolean modifyBlocks(Ref<EntityStore> ref, BrushConfig brushConfig, BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull BrushConfigEditStore edit, int x, int y, int z, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setBlock(x, y, z, data.mainBlock)`
- **method** `public SmoothOperation()`
- **ctor** `super("Smooth Blocks", "Smooths the blocks within the brush area as to make the area more natural looking", true)`
- **method** `void updateVolumeAndRadius()`  
  _private_
- **ctor** `updateVolumeAndRadius()`
- **ctor** `valueOf(2)`

