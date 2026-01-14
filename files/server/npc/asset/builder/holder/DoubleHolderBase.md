# server/npc/asset/builder/holder/DoubleHolderBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/DoubleHolderBase.java`

## Types

### class `DoubleHolderBase`

```java
abstract class DoubleHolderBase extends ValueHolder /* */
```

#### Fields

- `DoubleValidator doubleValidator`  
  _protected_
- `List<ObjDoubleConsumer<ExecutionContext>> relationValidators`  
  _protected_
- `double value`
- `return value`

#### Methods / Constructors

- **ctor** `accept(executionContext, value)`
- **ctor** `add(validator)`
- **method** `void addRelationValidator(ObjDoubleConsumer<ExecutionContext> validator)`  
  _public_
- **method** `protected DoubleHolderBase()`
- **ctor** `for(ObjDoubleConsumer<ExecutionContext> executionContextConsumer : this.relationValidators)`
- **ctor** `getNumber(executionContext)`
- **method** `new ObjectArrayList()`
- **method** `double rawGet(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, DoubleValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, double defaultValue, DoubleValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `super(ValueType.NUMBER)`
- **ctor** `validate(value)`
- **method** `void validate(double value)`  
  _public_
- **method** `void validateRelations(ExecutionContext executionContext, double value)`  
  _protected_

