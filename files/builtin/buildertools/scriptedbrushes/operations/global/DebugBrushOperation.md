# builtin/buildertools/scriptedbrushes/operations/global/DebugBrushOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/global/DebugBrushOperation.java`

## Types

### class `DebugBrushOperation`

```java
public class DebugBrushOperation extends GlobalBrushOperation /* */
```

#### Fields

- `Boolean breakOnError`  
  _private_
- `BuilderCodec<DebugBrushOperation> CODEC`  
  _final_
- `Boolean enableBreakpoints`  
  _private_
- `BrushConfigCommandExecutor.DebugOutputTarget outputTarget`  
  _private_
- `Boolean printOperations`  
  _private_
- `Boolean stepThrough`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public DebugBrushOperation()`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setDebugOutputTarget(this.outputTarget)`
- **ctor** `super("Debug Step-Through", "Debug options for scripted brushes")`
- **ctor** `valueOf(false)`
- **ctor** `valueOf(false)`
- **ctor** `valueOf(false)`
- **ctor** `valueOf(false)`

