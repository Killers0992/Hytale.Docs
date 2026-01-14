# builtin/buildertools/scriptedbrushes/operations/sequential/saveandload/PersistentDataOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/saveandload/PersistentDataOperation.java`

## Types

### class `PersistentDataOperation`

```java
public class PersistentDataOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<PersistentDataOperation> CODEC`  
  _final_
- `Integer modifierArg`  
  _public_
- `int newValue`
- `ArgTypes.IntegerOperation operationArg`  
  _public_
- `int persistentVariable`
- `String variableNameArg`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getPersistentVariableOrDefault(this.variableNameArg, 0)`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `public PersistentDataOperation()`
- **ctor** `println(this.variableNameArg + ": " + this.variableNameArg)`
- **ctor** `setPersistentVariable(this.variableNameArg, newValue)`
- **ctor** `super("Persistent Data", "Store and operate on data that sticks around between executions", false)`
- **ctor** `valueOf(0)`

