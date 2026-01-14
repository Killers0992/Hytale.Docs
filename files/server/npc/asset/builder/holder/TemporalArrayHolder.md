# server/npc/asset/builder/holder/TemporalArrayHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/TemporalArrayHolder.java`

## Types

### class `TemporalArrayHolder`

```java
public class TemporalArrayHolder extends StringArrayHolder /* */
```

#### Fields

- `String[] array`
- `String[] array`
- `TemporalAmount[] cachedTemporalArray`  
  _private_
- `int i`
- `int length`
- `< length`
- `return null`
- `String period`
- `TemporalAmount[] result`
- `return result`
- `String text`
- `TemporalArrayValidator validator`  
  _protected_
- `TemporalAmount[] value`
- `return value`
- `TemporalAmount[] value`
- `return value`

#### Methods / Constructors

- **ctor** `catch(DateTimeParseException e)`
- **ctor** `catch(DateTimeParseException e2)`
- **method** `TemporalAmount[] convertStringToTemporalArray(@Nullable String[] source)`  
  _static_
- **ctor** `convertStringToTemporalArray(array)`
- **ctor** `convertStringToTemporalArray(array)`
- **ctor** `for(int i = 0; i < length; i++)`
- **ctor** `getStringArray(null)`
- **ctor** `getStringArray(executionContext)`
- **method** `TemporalAmount[] getTemporalArray(ExecutionContext executionContext)`  
  _public_
- **ctor** `parse(period)`
- **ctor** `parse(period)`
- **ctor** `rawGetTemporalArray(executionContext)`
- **method** `TemporalAmount[] rawGetTemporalArray(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, int minLength, int maxLength, TemporalArrayValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, minLength, maxLength, name, builderParameters)`
- **ctor** `validate(this.cachedTemporalArray)`
- **ctor** `validate(value)`
- **method** `void validate(@Nullable TemporalAmount[] value)`  
  _public_
- **ctor** `validateLength(value.length)`

