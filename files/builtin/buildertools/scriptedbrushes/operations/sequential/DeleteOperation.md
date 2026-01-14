# builtin/buildertools/scriptedbrushes/operations/sequential/DeleteOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/DeleteOperation.java`

## Types

### class `DeleteOperation`

```java
public class DeleteOperation extends SequenceBrushOperation
```

#### Fields

- `BuilderCodec<DeleteOperation> CODEC`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public DeleteOperation()`
- **method** `boolean modifyBlocks(Ref<EntityStore> ref, BrushConfig brushConfig, BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull BrushConfigEditStore edit, int x, int y, int z, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setMaterial(x, y, z, Material.EMPTY)`
- **ctor** `super("Delete", "Remove all blocks and fluids in the area", true)`

