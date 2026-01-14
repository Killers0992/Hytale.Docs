# server/npc/corecomponents/builders/BuilderSensorWithEntityFilters.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/builders/BuilderSensorWithEntityFilters.java`

## Types

### class `BuilderSensorWithEntityFilters`

```java
abstract class BuilderSensorWithEntityFilters extends BuilderSensorBase
```

#### Fields

- `List<IEntityFilter> builtFilters`
- `BuilderObjectListHelper<IEntityFilter> filters`  
  _final_
- `InstructionContextHelper instructionContextHelper`
- `ObjectArrayList<IEntityFilter> objectArrayList`
- `boolean result`
- `return result`

#### Methods / Constructors

- **ctor** `build(support)`
- **method** `new BuilderValidationHelper(this.fileName, null, this.internalReferenceResolver, null, instructionContextHelper, this.extraInfo, this.evaluators, this.readErrors)`
- **ctor** `buildProvidedFilters(builtFilters)`
- **method** `BuilderValidationHelper createFilterValidationHelper(ComponentContext context)`  
  _protected_
- **method** `IEntityFilter[] getFilters(@Nonnull BuilderSupport support, @Nullable ISensorEntityPrioritiser prioritiser, ComponentContext context)`  
  _public_
- **method** `new ObjectArrayList()`
- **ctor** `popFilterSet()`
- **ctor** `pushFilterSet()`
- **ctor** `setComponentContext(context)`
- **ctor** `setCurrentComponentContext(context)`
- **ctor** `setCurrentComponentContext(null)`
- **ctor** `toArray(x$0 -> new IEntityFilter[x$0])`
- **ctor** `toArray(x$0 -> new IEntityFilter[x$0])`
- **method** `boolean validate(String configName, @Nonnull NPCLoadTimeValidationHelper validationHelper, @Nonnull ExecutionContext context, Scope globalScope, @Nonnull List<String> errors)`  
  _public_
- **ctor** `validate(configName, validationHelper, context, globalScope, errors)`
- **ctor** `validate(configName, validationHelper, this.builderManager, context, globalScope, errors)`

