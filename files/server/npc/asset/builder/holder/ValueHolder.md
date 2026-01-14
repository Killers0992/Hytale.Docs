# server/npc/asset/builder/holder/ValueHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/ValueHolder.java`

## Types

### class `ValueHolder`

```java
abstract class ValueHolder
```

#### Fields

- `BuilderExpression expression`  
  _protected_
- `boolean LOG_VALUES`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `String name`  
  _protected_
- `ValueType valueType`  
  _protected_

#### Methods / Constructors

- **ctor** `fromJSON(requiredJsonElement, builderParameters, this.valueType)`
- **ctor** `get("BuilderManager")`
- **ctor** `get()`
- **ctor** `getExpression()`
- **method** `String getExpressionString()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `boolean isStatic()`  
  _public_
- **ctor** `isStatic()`
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, String name, @Nonnull BuilderParameters builderParameters)`  
  _protected_
- **method** `void readJSON(@Nullable JsonElement optionalJsonElement, @Nonnull Supplier<BuilderExpression> defaultValue, String name, @Nonnull BuilderParameters builderParameters)`  
  _protected_
- **method** `void setName(String name)`  
  _public_
- **method** `void validate(ExecutionContext paramExecutionContext)`  
  _abstract_
- **method** `protected ValueHolder(ValueType valueType)`

