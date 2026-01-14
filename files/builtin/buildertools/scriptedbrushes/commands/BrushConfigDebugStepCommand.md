# builtin/buildertools/scriptedbrushes/commands/BrushConfigDebugStepCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/commands/BrushConfigDebugStepCommand.java`

## Types

### class `BrushConfigDebugStepCommand`

```java
public class BrushConfigDebugStepCommand extends AbstractPlayerCommand
```

#### Fields

- `BrushConfig brushConfig`
- `BrushConfigCommandExecutor brushConfigCommandExecutor`
- `SequenceBrushOperation brushOperation`
- `Message header`
- `int i`
- `int indexAtEnd`
- `int indexAtStart`
- `int j`
- `int numSteps`
- `< numSteps`
- `DefaultArg<Integer> numStepsArg`  
  _final_
- `ObjectArrayList<Message> objectArrayList`
- `PrototypePlayerBuilderToolSettings prototypeSettings`
- `BrushConfig.BCExecutionStatus status`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **method** `public BrushConfigDebugStepCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(int i = 0; i < numSteps; i++)`
- **ctor** `for(int j = indexAtStart; j <= indexAtEnd; j++)`
- **ctor** `get(j)`
- **ctor** `getBrushConfig()`
- **ctor** `getBrushConfigCommandExecutor()`
- **ctor** `getCurrentOperationIndex()`
- **ctor** `getCurrentOperationIndex()`
- **ctor** `if(status == BrushConfig.BCExecutionStatus.Complete)`
- **ctor** `intValue()`
- **method** `new ObjectArrayList()`
- **ctor** `super("step", "Advance one or more steps into your order of operations brush config debug")`
- **ctor** `translation("server.commands.brushConfig.debug.executed")`

