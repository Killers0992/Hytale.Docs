# server/npc/asset/builder/holder/BooleanHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/BooleanHolder.java`

## Types

### class `BooleanHolder`

```java
public class BooleanHolder extends ValueHolder /* */
```

#### Fields

- `Boolean>> relationValidators`
- `boolean value`
- `return value`

#### Methods / Constructors

- **ctor** `add(validator)`
- **method** `void addRelationValidator(BiConsumer<ExecutionContext, Boolean> validator)`  
  _public_
- **method** `public BooleanHolder()`
- **ctor** `get(context)`
- **method** `boolean get(ExecutionContext executionContext)`  
  _public_
- **ctor** `getBoolean(executionContext)`
- **method** `new ObjectArrayList()`
- **ctor** `rawGet(executionContext)`
- **method** `boolean rawGet(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, boolean defaultValue, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `super(ValueType.BOOLEAN)`
- **method** `void validate(ExecutionContext context)`  
  _public_
- **ctor** `validateRelations(executionContext, value)`
- **method** `void validateRelations(ExecutionContext executionContext, boolean value)`  
  _protected_

