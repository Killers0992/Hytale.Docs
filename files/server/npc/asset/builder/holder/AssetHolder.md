# server/npc/asset/builder/holder/AssetHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/AssetHolder.java`

## Types

### class `AssetHolder`

```java
public class AssetHolder extends StringHolderBase /* */
```

#### Fields

- `AssetValidator assetValidator`  
  _protected_
- `String value`
- `return value`
- `String value`
- `return value`

#### Methods / Constructors

- **ctor** `get(context)`
- **method** `String get(ExecutionContext executionContext)`  
  _public_
- **ctor** `getString(executionContext)`
- **ctor** `if(this.assetValidator != null)`
- **ctor** `rawGet(executionContext)`
- **method** `String rawGet(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, AssetValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, String defaultValue, AssetValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **method** `void staticValidate()`  
  _public_
- **method** `void validate(ExecutionContext context)`  
  _public_
- **ctor** `validateAsset(value, this.assetValidator, this.name, true)`
- **ctor** `validateRelations(executionContext, value)`

