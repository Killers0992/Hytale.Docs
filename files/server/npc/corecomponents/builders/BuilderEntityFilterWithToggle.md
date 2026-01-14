# server/npc/corecomponents/builders/BuilderEntityFilterWithToggle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/builders/BuilderEntityFilterWithToggle.java`

## Types

### class `BuilderEntityFilterWithToggle`

```java
abstract class BuilderEntityFilterWithToggle extends BuilderBase<IEntityFilter> /* */
```

#### Fields

- `BooleanHolder enabled`  
  _final_

#### Methods / Constructors

- **method** `new BooleanHolder()`
- **method** `Class<IEntityFilter> category()`  
  _public_
- **ctor** `get(context)`
- **ctor** `getBoolean(data, "Enabled", this.enabled, true, BuilderDescriptorState.Stable, "Whether this entity filter should be enabled", null)`
- **method** `boolean isEnabled(ExecutionContext context)`  
  _public_
- **method** `Builder<IEntityFilter> readCommonConfig(@Nonnull JsonElement data)`  
  _public_
- **ctor** `readCommonConfig(data)`

