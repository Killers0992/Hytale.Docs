# builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/loops/LoopRandomOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/loops/LoopRandomOperation.java`

## Types

### class `LoopRandomOperation`

```java
public class LoopRandomOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<LoopRandomOperation> CODEC`  
  _final_
- `int IDLE_STATE`  
  _final_
- `String indexNameArg`  
  _public_
- `int MAX_REPETITIONS`  
  _final_
- `int repetitions`
- `Integer> repetitionsArg`
- `int repetitionsRemaining`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `if(this.repetitionsRemaining == -1)`
- **ctor** `if(repetitions > 100)`
- **ctor** `if(this.repetitionsRemaining == 0)`
- **ctor** `loadOperatingIndex(this.indexNameArg, false)`
- **method** `public LoopRandomOperation()`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `randomlyChooseRepetitionsAmount()`
- **method** `int randomlyChooseRepetitionsAmount()`  
  _private_
- **method** `void resetInternalState()`  
  _public_
- **ctor** `setErrorFlag("Cannot have more than 100 repetitions")`
- **ctor** `super("Loop Operations Random Amount", "Loop the execution of instructions a random amount of times", false)`

