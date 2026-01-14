# server/npc/asset/builder/holder/StringArrayHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/StringArrayHolder.java`

## Types

### class `StringArrayHolder`

```java
public class StringArrayHolder extends ArrayHolder /* */
```

#### Fields

- `String[]>> relationValidators`
- `StringArrayValidator stringArrayValidator`  
  _protected_
- `String[] value`
- `return value`
- `String[] value`
- `return value`

#### Methods / Constructors

- **ctor** `accept(executionContext, value)`
- **ctor** `add(validator)`
- **method** `void addRelationValidator(BiConsumer<ExecutionContext, String[]> validator)`  
  _public_
- **ctor** `get(context)`
- **method** `String[] get(ExecutionContext executionContext)`  
  _public_
- **ctor** `getStringArray(executionContext)`
- **method** `new ObjectArrayList()`
- **ctor** `rawGet(executionContext)`
- **method** `String[] rawGet(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, int minLength, int maxLength, StringArrayValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, minLength, maxLength, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, int minLength, int maxLength, String[] defaultValue, StringArrayValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(optionalJsonElement, minLength, maxLength, defaultValue, name, builderParameters)`
- **method** `public StringArrayHolder()`
- **ctor** `super(ValueType.STRING_ARRAY)`
- **method** `void validate(ExecutionContext context)`  
  _public_
- **ctor** `validate(value)`
- **method** `void validate(@Nullable String[] value)`  
  _public_
- **ctor** `validateLength(value.length)`
- **ctor** `validateRelations(executionContext, value)`
- **method** `void validateRelations(ExecutionContext executionContext, String[] value)`  
  _protected_

