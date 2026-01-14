# builtin/buildertools/scriptedbrushes/operations/sequential/offsets/RandomOffsetOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/offsets/RandomOffsetOperation.java`

## Types

### class `RandomOffsetOperation`

```java
public class RandomOffsetOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<RandomOffsetOperation> CODEC`  
  _final_
- `Vector3i offset`
- `RelativeIntegerRange xOffsetArg`  
  _public_
- `RelativeIntegerRange yOffsetArg`  
  _public_
- `RelativeIntegerRange zOffsetArg`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `public RandomOffsetOperation()`
- **method** `new RelativeIntegerRange(1, 1)`
- **method** `new RelativeIntegerRange(1, 1)`
- **method** `new RelativeIntegerRange(1, 1)`
- **ctor** `setOriginOffset(offset)`
- **ctor** `super("Randomize Offset", "Randomly offset the brush location from the clicked origin", false)`

