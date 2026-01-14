# builtin/buildertools/scriptedbrushes/operations/sequential/BreakpointOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/BreakpointOperation.java`

## Types

### class `BreakpointOperation`

```java
public class BreakpointOperation extends SequenceBrushOperation
```

#### Fields

- `BuilderCodec<BreakpointOperation> CODEC`  
  _final_
- `JumpIfCompareOperation.BrushConfigIntegerComparison condition`  
  _private_
- `int currentIndex`
- `Boolean enterStepMode`  
  _private_
- `boolean hasAnyOutput`
- `String label`  
  _private_
- `String labelDisplay`
- `HytaleLogger LOGGER`  
  _final_
- `BrushConfigCommandExecutor.DebugOutputTarget outputTarget`
- `PlayerRef playerRefComponent`
- `Boolean printMessage`  
  _private_
- `Boolean printState`  
  _private_
- `String stateInfo`

#### Methods / Constructors

- **method** `public BreakpointOperation()`
- **ctor** `build()`
- **ctor** `forEnclosingClass()`
- **ctor** `getCurrentOperationIndex()`
- **ctor** `getDebugOutputTarget()`
- **ctor** `getInfo()`
- **ctor** `if(hasAnyOutput)`
- **ctor** `log("[Breakpoint] '%s' reached at operation #%d", labelDisplay, currentIndex)`
- **ctor** `log("[Breakpoint] [Operation #%d] %s", currentIndex, stateInfo)`
- **ctor** `log("[Breakpoint] '%s' - Entering step-through mode", labelDisplay)`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor executor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `return(target == BrushConfigCommandExecutor.DebugOutputTarget.Chat || target == BrushConfigCommandExecutor.DebugOutputTarget.Both)`
- **ctor** `return(target == BrushConfigCommandExecutor.DebugOutputTarget.Console || target == BrushConfigCommandExecutor.DebugOutputTarget.Both)`
- **ctor** `setInDebugSteppingMode(true)`
- **method** `boolean shouldSendToChat(BrushConfigCommandExecutor.DebugOutputTarget target)`  
  _private_
- **method** `boolean shouldSendToConsole(BrushConfigCommandExecutor.DebugOutputTarget target)`  
  _private_
- **ctor** `super("Breakpoint", "Debug breakpoint for scripted brushes", false)`
- **ctor** `valueOf(false)`
- **ctor** `valueOf(false)`
- **ctor** `valueOf(false)`

