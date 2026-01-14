# builtin/buildertools/scriptedbrushes/operations/sequential/offsets/OffsetOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/offsets/OffsetOperation.java`

## Types

### class `OffsetOperation`

```java
public class OffsetOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<OffsetOperation> CODEC`  
  _final_
- `boolean negateArg`  
  _public_
- `RelativeVector3i offsetArg`  
  _public_
- `Vector3i offsetVector`
- `int relativeFieldValue`
- `LoadIntFromToolArgOperation.TargetField targetFieldArg`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getValue(brushConfig)`
- **ctor** `if(this.targetFieldArg != LoadIntFromToolArgOperation.TargetField.None)`
- **ctor** `if(this.negateArg)`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `public OffsetOperation()`
- **ctor** `setOriginOffset(offsetVector)`
- **ctor** `super("Modify Offset", "Offset the brush location by a specified amount from the clicked origin", false)`

