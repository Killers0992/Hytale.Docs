# server/npc/corecomponents/builders/BuilderSensorEntityPrioritiserBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/builders/BuilderSensorEntityPrioritiserBase.java`

## Types

### class `BuilderSensorEntityPrioritiserBase`

```java
abstract class BuilderSensorEntityPrioritiserBase extends BuilderBase<ISensorEntityPrioritiser> /* */
```

#### Fields

- `Set<String> providedFilterTypes`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `protected BuilderSensorEntityPrioritiserBase(Set<String> providedFilterTypes)`
- **method** `Class<ISensorEntityPrioritiser> category()`  
  _public_
- **method** `Set<String> getProvidedFilterTypes()`  
  _protected_
- **method** `boolean isEnabled(ExecutionContext context)`  
  _public_
- **ctor** `setPrioritiserProvidedFilterTypes(this.providedFilterTypes)`
- **method** `boolean validate(String configName, @Nonnull NPCLoadTimeValidationHelper validationHelper, ExecutionContext context, Scope globalScope, @Nonnull List<String> errors)`  
  _public_
- **ctor** `validate(configName, validationHelper, context, globalScope, errors)`

