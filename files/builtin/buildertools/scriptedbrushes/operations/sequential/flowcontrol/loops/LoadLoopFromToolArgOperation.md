# builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/loops/LoadLoopFromToolArgOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/loops/LoadLoopFromToolArgOperation.java`

## Types

### class `LoadLoopFromToolArgOperation`

```java
public class LoadLoopFromToolArgOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderTool.ArgData argData`
- `String argNameArg`  
  _public_
- `Object argValue`
- `BuilderTool builderTool`
- `BuilderCodec<LoadLoopFromToolArgOperation> CODEC`  
  _final_
- `int IDLE_STATE`  
  _final_
- `String indexNameArg`  
  _public_
- `Integer intValue`
- `ItemStack itemStack`
- `int MAX_REPETITIONS`  
  _final_
- `Player playerComponent`
- `int repetitionsRemaining`  
  _private_
- `Object> toolArgs`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get(this.argNameArg)`
- **ctor** `getActiveBuilderTool(playerComponent)`
- **ctor** `getItemArgData(itemStack)`
- **ctor** `getItemInHand()`
- **ctor** `if(this.repetitionsRemaining == -1)`
- **ctor** `if(builderTool == null)`
- **ctor** `if(itemStack == null)`
- **ctor** `if(argValue instanceof Integer)`
- **ctor** `if(this.repetitionsRemaining == 0)`
- **ctor** `intValue()`
- **method** `public LoadLoopFromToolArgOperation()`
- **ctor** `loadOperatingIndex(this.indexNameArg, false)`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void resetInternalState()`  
  _public_
- **ctor** `setErrorFlag("LoadLoop: No active builder tool")`
- **ctor** `setErrorFlag("LoadLoop: No item in hand")`
- **ctor** `setErrorFlag("LoadLoop: Tool arg '" + this.argNameArg + "' not found")`
- **ctor** `setErrorFlag("Cannot have more than 100 repetitions, or negative repetitions")`
- **ctor** `super("Loop Operations", "Loop the execution of instructions a variable amount of times", false)`
- **ctor** `tool()`

