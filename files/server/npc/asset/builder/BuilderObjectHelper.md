# server/npc/asset/builder/BuilderObjectHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderObjectHelper.java`

## Types

### class `BuilderObjectHelper`

```java
abstract class BuilderObjectHelper implements BuilderContext /* */
```

#### Fields

- `BuilderParameters builderParameters`  
  _protected_
- `Class<?> classType`  
  _final_
- `BuilderContext owner`  
  _final_

#### Methods / Constructors

- **method** `T build(BuilderSupport paramBuilderSupport)`  
  _abstract_
- **method** `protected BuilderObjectHelper(Class<?> classType, BuilderContext owner)`
- **method** `Class<?> getClassType()`  
  _final_
- **method** `BuilderContext getOwner()`  
  _public_
- **method** `boolean isPresent()`  
  _abstract_
- **method** `void readConfig(JsonElement data, BuilderManager builderManager, BuilderParameters builderParameters, BuilderValidationHelper builderValidationHelper)`  
  _public_
- **method** `boolean validate(String paramString, NPCLoadTimeValidationHelper paramNPCLoadTimeValidationHelper, BuilderManager paramBuilderManager, ExecutionContext paramExecutionContext, Scope paramScope, List<String> paramList)`  
  _abstract_

