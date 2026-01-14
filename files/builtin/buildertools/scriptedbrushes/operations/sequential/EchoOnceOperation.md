# builtin/buildertools/scriptedbrushes/operations/sequential/EchoOnceOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/EchoOnceOperation.java`

## Types

### class `EchoOnceOperation`

```java
public class EchoOnceOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<EchoOnceOperation> CODEC`  
  _final_
- `boolean hasBeenExecuted`  
  _private_
- `String messageArg`  
  _private_
- `PlayerRef playerRefComponent`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public EchoOnceOperation()`
- **ctor** `if(!this.hasBeenExecuted)`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void resetInternalState()`  
  _public_
- **ctor** `super("Echo Once to Chat", "Print text to chat only on the first execution after brush load", false)`

