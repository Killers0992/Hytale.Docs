# builtin/buildertools/tooloperations/SmoothOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/tooloperations/SmoothOperation.java`

## Types

### class `SmoothOperation`

```java
public class SmoothOperation extends ToolOperation /* */
```

#### Fields

- `int currentBlock`
- `BuilderToolsPlugin.BuilderState.BlocksSampleData data`
- `int smoothRange`
- `int smoothStrength`
- `int smoothVolume`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `boolean execute0(int x, int y, int z)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `if(currentBlock != data.mainBlock && data.mainBlockCount > this.smoothVolume * 0.5F)`
- **ctor** `intValue()`
- **ctor** `setBlock(x, y, z, data.mainBlock)`
- **method** `public SmoothOperation(@Nonnull Ref<EntityStore> ref, @Nonnull BuilderToolOnUseInteraction packet, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `super(ref, packet, componentAccessor)`

