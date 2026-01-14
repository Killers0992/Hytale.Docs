# builtin/buildertools/scriptedbrushes/operations/sequential/MaterialOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/MaterialOperation.java`

## Types

### class `MaterialOperation`

```java
public class MaterialOperation extends SequenceBrushOperation /* */
```

#### Fields

- `String blockTypeArg`  
  _public_
- `WeightedMap.Builder<String> builder`
- `BuilderCodec<MaterialOperation> CODEC`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public MaterialOperation()`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `put(this.blockTypeArg, 1.0D)`
- **ctor** `super("Material", "Change the brush's material", false)`

