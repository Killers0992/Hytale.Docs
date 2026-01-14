# builtin/buildertools/scriptedbrushes/operations/sequential/LayerOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/LayerOperation.java`

## Types

### class `LayerOperation`

```java
public class LayerOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderTool.ArgData argData`
- `Object argValue`
- `int blockId`
- `BlockPattern blockPattern`
- `BuilderTool builderTool`
- `BuilderCodec<LayerOperation> CODEC`  
  _final_
- `int depth`
- `int depthTestingAt`
- `ItemStack itemStack`
- `List<LayerEntryCodec> layerArgs`  
  _private_
- `int maxDepth`
- `< maxDepth`
- `return null`
- `return null`
- `return null`
- `Player playerComponent`
- `Object> toolArgs`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(LayerEntryCodec entry : this.layerArgs)`
- **ctor** `for(int depth = 0; depth < maxDepth; depth++)`
- **ctor** `for(LayerEntryCodec entry : this.layerArgs)`
- **ctor** `getActiveBuilderTool(playerComponent)`
- **ctor** `getItemArgData(itemStack)`
- **ctor** `getItemInHand()`
- **ctor** `getToolArgs(ref, componentAccessor)`
- **method** `Object> getToolArgs(Ref<EntityStore> ref, ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `if(depth < depthTestingAt)`
- **ctor** `if(blockId >= 0)`
- **ctor** `if(argValue instanceof BlockPattern)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **method** `public LayerOperation()`
- **method** `boolean modifyBlocks(Ref<EntityStore> ref, BrushConfig brushConfig, BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull BrushConfigEditStore edit, int x, int y, int z, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `resolveBlockId(entry, toolArgs, brushConfig)`
- **method** `int resolveBlockId(LayerEntryCodec entry, @Nullable Map<String, Object> toolArgs, BrushConfig brushConfig)`  
  _private_
- **ctor** `setBlock(x, y, z, blockId)`
- **ctor** `super("Layer", "Replace blocks according to the specified layers in terms of their depth from the nearest air block", true)`
- **ctor** `tool()`

