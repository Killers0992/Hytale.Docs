# server/npc/asset/builder/holder/StringHolderBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/StringHolderBase.java`

## Types

### class `StringHolderBase`

```java
abstract class StringHolderBase extends ValueHolder /* */
```

#### Fields

- `String>> relationValidators`

#### Methods / Constructors

- **ctor** `accept(executionContext, value)`
- **ctor** `add(validator)`
- **method** `void addRelationValidator(BiConsumer<ExecutionContext, String> validator)`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `protected StringHolderBase()`
- **ctor** `super(ValueType.STRING)`
- **method** `void validateRelations(ExecutionContext executionContext, String value)`  
  _protected_

