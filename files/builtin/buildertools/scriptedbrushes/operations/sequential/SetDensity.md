# builtin/buildertools/scriptedbrushes/operations/sequential/SetDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/SetDensity.java`

## Types

### class `SetDensity`

```java
public class SetDensity extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderCodec<SetDensity> CODEC`  
  _final_
- `Integer density`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `public SetDensity()`
- **ctor** `super("Density", "Sets the random chance that any given block being set will actually get set, otherwise getting cancelled. Ex: a value of 30 is a 30% chance blocks will appear with a set operation.", false)`
- **ctor** `valueOf(100)`

