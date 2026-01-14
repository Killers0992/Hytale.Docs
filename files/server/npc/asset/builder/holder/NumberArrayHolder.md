# server/npc/asset/builder/holder/NumberArrayHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/NumberArrayHolder.java`

## Types

### class `NumberArrayHolder`

```java
public class NumberArrayHolder extends ArrayHolder /* */
```

#### Fields

- `DoubleArrayValidator doubleArrayValidator`  
  _protected_
- `IntArrayValidator intArrayValidator`  
  _protected_
- `double[] value`
- `return value`
- `double[] value`
- `return value`
- `int[] value`
- `return value`
- `int[] value`
- `return value`

#### Methods / Constructors

- **ctor** `get(context)`
- **method** `double[] get(ExecutionContext executionContext)`  
  _public_
- **method** `int[] getIntArray(ExecutionContext executionContext)`  
  _public_
- **ctor** `getIntegerArray(executionContext)`
- **ctor** `getNumberArray(executionContext)`
- **method** `public NumberArrayHolder()`
- **ctor** `rawGet(executionContext)`
- **method** `double[] rawGet(ExecutionContext executionContext)`  
  _public_
- **ctor** `rawGetIntArray(executionContext)`
- **method** `int[] rawGetIntArray(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, int minLength, int maxLength, IntArrayValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, minLength, maxLength, name, builderParameters)`
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, int minLength, int maxLength, DoubleArrayValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, minLength, maxLength, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, int minLength, int maxLength, int[] defaultValue, IntArrayValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **method** `void readJSON(JsonElement optionalJsonElement, int minLength, int maxLength, double[] defaultValue, DoubleArrayValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(optionalJsonElement, minLength, maxLength, defaultValue, name, builderParameters)`
- **ctor** `super(ValueType.NUMBER_ARRAY)`
- **method** `void validate(ExecutionContext context)`  
  _public_
- **ctor** `validate(value)`
- **ctor** `validate(value)`
- **method** `void validate(@Nullable int[] value)`  
  _public_
- **method** `void validate(@Nullable double[] value)`  
  _public_
- **ctor** `validateLength(value.length)`
- **ctor** `validateLength(value.length)`

