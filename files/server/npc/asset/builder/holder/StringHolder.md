# server/npc/asset/builder/holder/StringHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/StringHolder.java`

## Types

### class `StringHolder`

```java
public class StringHolder extends StringHolderBase /* */
```

#### Fields

- `StringValidator stringValidator`  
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
- **ctor** `rawGet(executionContext)`
- **method** `String rawGet(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, StringValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, String defaultValue, StringValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **method** `void validate(ExecutionContext context)`  
  _public_
- **ctor** `validate(value)`
- **method** `void validate(String value)`  
  _public_
- **ctor** `validateRelations(executionContext, value)`

