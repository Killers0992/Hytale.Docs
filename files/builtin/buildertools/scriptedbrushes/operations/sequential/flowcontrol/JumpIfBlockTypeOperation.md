# builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/JumpIfBlockTypeOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/JumpIfBlockTypeOperation.java`

## Types

### class `JumpIfBlockTypeOperation`

```java
public class JumpIfBlockTypeOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BlockMask blockMaskArg`  
  _public_
- `Vector3i brushOriginAfterOffset`
- `BuilderCodec<JumpIfBlockTypeOperation> CODEC`  
  _final_
- `Vector3i currentBrushOrigin`
- `String indexVariableNameArg`  
  _public_
- `List<RelativeVector3i> offsetListArg`  
  _public_
- `int targetBlockId`
- `int targetFluidId`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(RelativeVector3i offset : this.offsetListArg)`
- **ctor** `getBlock(brushOriginAfterOffset.x, brushOriginAfterOffset.y, brushOriginAfterOffset.z)`
- **ctor** `getFluid(brushOriginAfterOffset.x, brushOriginAfterOffset.y, brushOriginAfterOffset.z)`
- **ctor** `getOriginAfterOffset()`
- **ctor** `if(currentBrushOrigin == null)`
- **method** `public JumpIfBlockTypeOperation()`
- **ctor** `loadOperatingIndex(this.indexVariableNameArg)`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `of()`
- **ctor** `resolve(currentBrushOrigin)`
- **ctor** `setErrorFlag("Could not find the origin for the operation.")`
- **ctor** `super("Jump If Block Type Comparison", "Jump the execution of the stack based on a block type comparison", false)`

