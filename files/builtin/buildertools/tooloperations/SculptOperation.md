# builtin/buildertools/tooloperations/SculptOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/tooloperations/SculptOperation.java`

## Types

### class `SculptOperation`

```java
public class SculptOperation extends ToolOperation /* */
```

#### Fields

- `int brushDensity`  
  _final_
- `int currentBlock`
- `BuilderToolsPlugin.BuilderState.BlocksSampleData data`
- `BuilderToolsPlugin.BuilderState.BlocksSampleData data`
- `boolean isAltPlaySculptBrushModDown`  
  _final_
- `Material material`
- `LongOpenHashSet packedPlacedBlockPositions`  
  _private_
- `PrototypePlayerBuilderToolSettings prototypePlayerBuilderToolSettings`
- `int smoothRadius`  
  _final_
- `int smoothRange`
- `int smoothStrength`
- `int smoothVolume`  
  _final_
- `return true`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `addIgnoredPaintOperation()`
- **ctor** `block(data.mainBlockNotAir)`
- **method** `boolean execute0(int x, int y, int z)`
- **ctor** `fromPattern(this.pattern, this.random)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBrushDensity()`
- **ctor** `if(this.isAltPlaySculptBrushModDown)`
- **ctor** `if(currentBlock != data.mainBlock && data.mainBlockCount > this.smoothVolume * 0.5F)`
- **method** `else if(this.interactionType == InteractionType.Primary)`
- **method** `else if(this.interactionType == InteractionType.Secondary)`
- **ctor** `intValue()`
- **ctor** `min(smoothStrength, 4)`
- **method** `public SculptOperation(@Nonnull Ref<EntityStore> ref, @Nonnull Player player, @Nonnull BuilderToolOnUseInteraction packet, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `setMaterial(x, y, z, Material.EMPTY)`
- **ctor** `setMaterial(x, y, z, material)`
- **ctor** `super(ref, packet, componentAccessor)`

