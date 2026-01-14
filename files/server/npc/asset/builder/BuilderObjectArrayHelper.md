# server/npc/asset/builder/BuilderObjectArrayHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderObjectArrayHelper.java`

## Types

### class `BuilderObjectArrayHelper`

```java
abstract class BuilderObjectArrayHelper extends BuilderObjectHelper<T> /* */
```

#### Fields

- `JsonArray array`
- `BuilderObjectReferenceHelper<U> builderObjectReferenceHelper`
- `BuilderObjectReferenceHelper[] builders`  
  _protected_
- `BuilderFactory<U> factory`
- `int index`
- `String label`  
  _protected_
- `boolean result`
- `return result`
- `String string`
- `return true`

#### Methods / Constructors

- **method** `public BuilderObjectArrayHelper(Class<?> classType, BuilderContext owner)`
- **ctor** `createReferenceHelper()`
- **method** `BuilderObjectReferenceHelper<U> createReferenceHelper()`  
  _protected_
- **ctor** `for(JsonElement element : array)`
- **ctor** `for(BuilderObjectReferenceHelper builder : this.builders)`
- **ctor** `getAsJsonArray()`
- **ctor** `getFactory(this.classType)`
- **method** `String getLabel()`  
  _public_
- **method** `boolean hasNoElements()`  
  _public_
- **method** `boolean isEmpty()`  
  _public_
- **method** `boolean isPresent()`  
  _public_
- **method** `void readConfig(@Nonnull JsonElement data, @Nonnull BuilderManager builderManager, @Nonnull BuilderParameters builderParameters, @Nonnull BuilderValidationHelper builderValidationHelper)`  
  _public_
- **ctor** `readConfig(data, builderManager, builderParameters, builderValidationHelper)`
- **ctor** `readConfig(element, factory, builderManager, builderParameters, builderValidationHelper)`
- **ctor** `return(this.builders != null)`
- **ctor** `return(this.builders == null || this.builders.length == 0)`
- **method** `void setLabel(String label)`  
  _public_
- **ctor** `super(classType, owner)`
- **ctor** `toString()`
- **method** `boolean validate(String configName, NPCLoadTimeValidationHelper loadTimeValidationHelper, @Nonnull BuilderManager manager, @Nonnull ExecutionContext context, Scope globalScope, @Nonnull List<String> errors)`  
  _public_
- **ctor** `validate(configName, loadTimeValidationHelper, manager, context, globalScope, errors)`

