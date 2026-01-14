# server/npc/corecomponents/entity/filters/builders/BuilderEntityFilterMany.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/builders/BuilderEntityFilterMany.java`

## Types

### class `BuilderEntityFilterMany`

```java
abstract class BuilderEntityFilterMany extends BuilderEntityFilterWithToggle
```

#### Fields

- `BuilderObjectListHelper<IEntityFilter> objectListHelper`  
  _protected_
- `boolean result`
- `return result`

#### Methods / Constructors

- **ctor** `add("logic")`
- **ctor** `popFilterSet()`
- **ctor** `pushFilterSet()`
- **method** `Builder<IEntityFilter> readConfig(@Nonnull JsonElement data)`  
  _public_
- **method** `void registerTags(@Nonnull Set<String> tags)`  
  _public_
- **ctor** `registerTags(tags)`
- **method** `boolean validate(String configName, @Nonnull NPCLoadTimeValidationHelper validationHelper, @Nonnull ExecutionContext context, Scope globalScope, @Nonnull List<String> errors)`  
  _public_
- **ctor** `validate(configName, validationHelper, context, globalScope, errors)`
- **ctor** `validate(configName, validationHelper, this.builderManager, context, globalScope, errors)`

