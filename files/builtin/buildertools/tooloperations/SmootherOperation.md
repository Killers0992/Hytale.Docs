# builtin/buildertools/tooloperations/SmootherOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/tooloperations/SmootherOperation.java`

## Types

### class `SmootherOperation`

```java
public class SmootherOperation extends ToolOperation /* */
```

#### Fields

- `int baseStrength`
- `int currentBlock`
- `BuilderToolsPlugin.BuilderState.SmoothSampleData data`
- `boolean removing`
- `float strength`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `boolean execute0(int x, int y, int z)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `if(data.solidStrength > this.strength)`
- **ctor** `if(currentBlock != data.solidBlock)`
- **method** `else if(currentBlock != data.fillerBlock)`
- **ctor** `intValue()`
- **ctor** `setBlock(x, y, z, data.solidBlock)`
- **ctor** `setBlock(x, y, z, data.fillerBlock)`
- **method** `public SmootherOperation(@Nonnull Ref<EntityStore> ref, @Nonnull Player player, @Nonnull BuilderToolOnUseInteraction packet, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `super(ref, packet, componentAccessor)`

