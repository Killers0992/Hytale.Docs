# builtin/buildertools/scriptedbrushes/operations/sequential/ReplaceOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/ReplaceOperation.java`

## Types

### class `ReplaceOperation`

```java
public class ReplaceOperation extends SequenceBrushOperation /* */
```

#### Fields

- `int block`
- `String blockTypeKeyToReplace`  
  _public_
- `BuilderCodec<ReplaceOperation> CODEC`  
  _final_
- `BlockPattern replacementBlocks`  
  _public_
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getBlock(x, y, z)`
- **method** `boolean modifyBlocks(Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull BrushConfigEditStore edit, int x, int y, int z, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `parse("Rock_Stone")`
- **method** `public ReplaceOperation()`
- **ctor** `super("Replace Blocks", "Replace one kind of block with another pattern of blocks within the current brush editing area", true)`

