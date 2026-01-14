# server/npc/corecomponents/builders/BuilderActionBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/builders/BuilderActionBase.java`

## Types

### class `BuilderActionBase`

```java
abstract class BuilderActionBase extends BuilderBase<Action> /* */
```

#### Fields

- `boolean once`  
  _protected_
- `return true`
- `return true`

#### Methods / Constructors

- **method** `boolean canRequireFeature()`  
  _public_
- **method** `Class<Action> category()`  
  _final_
- **ctor** `getBoolean(data, "Once", v -> this.once = v, false, BuilderDescriptorState.Stable, "Execute only once", null)`
- **method** `boolean isEnabled(ExecutionContext context)`  
  _final_
- **method** `boolean isOnce()`  
  _public_
- **method** `Builder<Action> readCommonConfig(@Nonnull JsonElement data)`  
  _public_
- **ctor** `readCommonConfig(data)`

