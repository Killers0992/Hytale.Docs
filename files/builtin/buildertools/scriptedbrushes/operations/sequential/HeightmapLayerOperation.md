# builtin/buildertools/scriptedbrushes/operations/sequential/HeightmapLayerOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/HeightmapLayerOperation.java`

## Types

### class `HeightmapLayerOperation`

```java
public class HeightmapLayerOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderTool.ArgData argData`
- `Object argValue`
- `int blockId`
- `BlockPattern blockPattern`
- `BuilderTool builderTool`
- `WorldChunk chunk`
- `BuilderCodec<HeightmapLayerOperation> CODEC`  
  _final_
- `int depth`
- `int depthTestingAt`
- `ItemStack itemStack`
- `List<LayerEntryCodec> layerArgs`  
  _private_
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
- **ctor** `getActiveBuilderTool(playerComponent)`
- **ctor** `getItemArgData(itemStack)`
- **ctor** `getItemInHand()`
- **ctor** `getToolArgs(ref, componentAccessor)`
- **method** `Object> getToolArgs(Ref<EntityStore> ref, ComponentAccessor<EntityStore> componentAccessor)`
- **method** `public HeightmapLayerOperation()`
- **ctor** `if(depth < depthTestingAt)`
- **ctor** `if(blockId >= 0)`
- **ctor** `if(argValue instanceof BlockPattern)`
- **ctor** `intValue()`
- **method** `boolean modifyBlocks(Ref<EntityStore> ref, BrushConfig brushConfig, BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull BrushConfigEditStore edit, int x, int y, int z, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `resolveBlockId(entry, toolArgs, brushConfig)`
- **method** `int resolveBlockId(LayerEntryCodec entry, @Nullable Map<String, Object> toolArgs, BrushConfig brushConfig)`  
  _private_
- **ctor** `setBlock(x, y, z, blockId)`
- **ctor** `super("Heightmap Layer", "Replace blocks according to the specified layers in terms of their depth from the tallest block in its column", true)`
- **ctor** `tool()`

