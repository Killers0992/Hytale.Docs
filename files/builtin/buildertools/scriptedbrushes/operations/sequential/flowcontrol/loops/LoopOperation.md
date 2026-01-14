# builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/loops/LoopOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/loops/LoopOperation.java`

## Types

### class `LoopOperation`

```java
public class LoopOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<LoopOperation> CODEC`  
  _final_
- `int IDLE_STATE`  
  _final_
- `String indexNameArg`  
  _public_
- `int MAX_REPETITIONS`  
  _final_
- `Integer repetitionsArg`  
  _public_
- `int repetitionsRemaining`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `if(this.repetitionsRemaining == -1)`
- **ctor** `if(this.repetitionsRemaining == 0)`
- **ctor** `intValue()`
- **ctor** `loadOperatingIndex(this.indexNameArg, false)`
- **method** `public LoopOperation()`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void resetInternalState()`  
  _public_
- **ctor** `setErrorFlag("Cannot have more than 100 repetitions, or negative repetitions")`
- **ctor** `super("Loop Operations", "Loop the execution of instructions a set amount of times", false)`
- **ctor** `valueOf(0)`

