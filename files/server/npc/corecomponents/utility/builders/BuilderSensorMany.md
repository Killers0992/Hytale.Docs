# server/npc/corecomponents/utility/builders/BuilderSensorMany.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/builders/BuilderSensorMany.java`

## Types

### class `BuilderSensorMany`

```java
abstract class BuilderSensorMany extends BuilderSensorBase
```

#### Fields

- `BuilderObjectListHelper<Sensor> objectListHelper`  
  _protected_
- `String slot`
- `StringHolder unlockTargetSlot`  
  _final_

#### Methods / Constructors

- **ctor** `add("logic")`
- **method** `int getAutoUnlockedTargetSlot(@Nonnull BuilderSupport support)`  
  _public_
- **ctor** `getTargetSlot(slot)`
- **ctor** `preventParameterOverride()`
- **method** `Builder<Sensor> readConfig(@Nonnull JsonElement data)`  
  _public_
- **method** `void registerTags(@Nonnull Set<String> tags)`  
  _public_
- **ctor** `registerTags(tags)`
- **method** `new StringHolder()`
- **method** `boolean validate(String configName, @Nonnull NPCLoadTimeValidationHelper validationHelper, @Nonnull ExecutionContext context, Scope globalScope, @Nonnull List<String> errors)`  
  _public_
- **ctor** `validate(configName, validationHelper, this.builderManager, context, globalScope, errors)`

