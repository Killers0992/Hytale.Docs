# builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/JumpIfStringMatchOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/JumpIfStringMatchOperation.java`

## Types

### class `JumpIfStringMatchOperation`

```java
public class JumpIfStringMatchOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<JumpIfStringMatchOperation> CODEC`  
  _final_
- `String indexVariableNameArg`  
  _public_
- `String sideOneArg`  
  _public_
- `String sideTwoArg`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public JumpIfStringMatchOperation()`
- **ctor** `loadOperatingIndex(this.indexVariableNameArg)`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `super("Jump If String Matches", "Jump the execution of the stack to the stored point if a string matches, useful for macro commands.", false)`

