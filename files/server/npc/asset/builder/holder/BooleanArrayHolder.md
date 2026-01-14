# server/npc/asset/builder/holder/BooleanArrayHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/BooleanArrayHolder.java`

## Types

### class `BooleanArrayHolder`

```java
public class BooleanArrayHolder extends ArrayHolder /* */
```

#### Fields

- `BooleanArrayValidator booleanArrayValidator`  
  _protected_
- `boolean[] value`
- `return value`
- `boolean[] value`
- `return value`

#### Methods / Constructors

- **method** `public BooleanArrayHolder()`
- **ctor** `get(context)`
- **method** `boolean[] get(ExecutionContext executionContext)`  
  _public_
- **ctor** `getBooleanArray(executionContext)`
- **ctor** `rawGet(executionContext)`
- **method** `boolean[] rawGet(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, int minLength, int maxLength, BooleanArrayValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, minLength, maxLength, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, int minLength, int maxLength, boolean[] defaultValue, BooleanArrayValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(optionalJsonElement, minLength, maxLength, defaultValue, name, builderParameters)`
- **ctor** `super(ValueType.BOOLEAN_ARRAY)`
- **method** `void validate(ExecutionContext context)`  
  _public_
- **ctor** `validate(value)`
- **method** `void validate(@Nullable boolean[] value)`  
  _public_
- **ctor** `validateLength(value.length)`

