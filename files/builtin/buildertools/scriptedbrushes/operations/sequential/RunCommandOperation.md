# builtin/buildertools/scriptedbrushes/operations/sequential/RunCommandOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/RunCommandOperation.java`

## Types

### class `RunCommandOperation`

```java
public class RunCommandOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<RunCommandOperation> CODEC`  
  _final_
- `String commandArg`  
  _private_
- `String commandString`
- `Matcher matcher`
- `Vector3i origin`
- `Player playerComponent`
- `Pattern regexBracketPattern`  
  _final_
- `String replacementValue`
- `String variableName`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getOrigin()`
- **ctor** `matcher(commandString)`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `public RunCommandOperation()`
- **ctor** `substring(1)`
- **ctor** `super("runCommand", "Runs a command, see help for argument replacements", false)`

