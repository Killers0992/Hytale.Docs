# server/npc/asset/builder/holder/IntHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/IntHolder.java`

## Types

### class `IntHolder`

```java
public class IntHolder extends ValueHolder /* */
```

#### Fields

- `IntValidator intValidator`  
  _protected_
- `List<ObjIntConsumer<ExecutionContext>> relationValidators`  
  _protected_
- `int value`
- `return value`
- `int value`
- `return value`

#### Methods / Constructors

- **ctor** `accept(executionContext, value)`
- **ctor** `add(validator)`
- **method** `void addRelationValidator(ObjIntConsumer<ExecutionContext> validator)`  
  _public_
- **ctor** `get(context)`
- **method** `int get(ExecutionContext executionContext)`  
  _public_
- **method** `public IntHolder()`
- **method** `new ObjectArrayList()`
- **ctor** `rawGet(executionContext)`
- **method** `int rawGet(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, IntValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, int defaultValue, IntValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `super(ValueType.NUMBER)`
- **method** `void validate(ExecutionContext context)`  
  _public_
- **ctor** `validate(value)`
- **method** `void validate(int value)`  
  _public_
- **ctor** `validateRelations(executionContext, value)`
- **method** `void validateRelations(ExecutionContext executionContext, int value)`  
  _protected_

