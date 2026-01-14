# server/npc/corecomponents/builders/BuilderSensorBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/builders/BuilderSensorBase.java`

## Types

### class `BuilderSensorBase`

```java
abstract class BuilderSensorBase extends BuilderBase<Sensor> /* */
```

#### Fields

- `BooleanHolder enabled`  
  _final_
- `boolean once`  
  _protected_

#### Methods / Constructors

- **method** `new BooleanHolder()`
- **method** `Class<Sensor> category()`  
  _public_
- **ctor** `get(context)`
- **ctor** `getBoolean(data, "Once", aBoolean -> this.once = aBoolean, false, BuilderDescriptorState.Stable, "Sensor only triggers once", null)`
- **ctor** `getBoolean(data, "Enabled", this.enabled, true, BuilderDescriptorState.Stable, "Whether this sensor should be enabled on the NPC", null)`
- **method** `boolean getOnce()`  
  _public_
- **method** `boolean isEnabled(ExecutionContext context)`  
  _public_
- **method** `Builder<Sensor> readCommonConfig(@Nonnull JsonElement data)`  
  _public_
- **ctor** `readCommonConfig(data)`
- **method** `void setOnce(boolean once)`  
  _public_
- **ctor** `updateParentSensorOnce(this.once)`
- **method** `boolean validate(String configName, @Nonnull NPCLoadTimeValidationHelper validationHelper, ExecutionContext context, Scope globalScope, @Nonnull List<String> errors)`  
  _public_
- **ctor** `validate(configName, validationHelper, context, globalScope, errors)`

