# server/npc/asset/builder/holder/AssetArrayHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/AssetArrayHolder.java`

## Types

### class `AssetArrayHolder`

```java
public class AssetArrayHolder extends StringArrayHolder /* */
```

#### Fields

- `AssetValidator assetValidator`  
  _protected_
- `String[] value`
- `return value`
- `String[] value`
- `return value`

#### Methods / Constructors

- **method** `String[] get(ExecutionContext executionContext)`  
  _public_
- **ctor** `getStringArray(executionContext)`
- **ctor** `if(this.assetValidator != null)`
- **ctor** `rawGet(executionContext)`
- **method** `String[] rawGet(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, int minLength, int maxLength, AssetValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, minLength, maxLength, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, int minLength, int maxLength, String[] defaultValue, AssetValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(optionalJsonElement, minLength, maxLength, defaultValue, name, builderParameters)`
- **method** `void staticValidate()`  
  _public_
- **ctor** `validateAssetList(value, this.assetValidator, this.name, true)`
- **ctor** `validateRelations(executionContext, value)`

