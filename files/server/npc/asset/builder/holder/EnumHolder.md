# server/npc/asset/builder/holder/EnumHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/EnumHolder.java`

## Types

### class `EnumHolder`

```java
public class EnumHolder extends Enum<E>> /* */ extends StringHolderBase /* */
```

#### Fields

- `E[] enumConstants`  
  _private_
- `E>> enumRelationValidators`
- `E value`  
  _private_
- `E value`
- `return value`

#### Methods / Constructors

- **ctor** `accept(context, value)`
- **ctor** `add(validator)`
- **method** `void addEnumRelationValidator(BiConsumer<ExecutionContext, E> validator)`  
  _public_
- **ctor** `get(context)`
- **method** `E get(ExecutionContext executionContext)`  
  _public_
- **ctor** `getEnumConstants()`
- **ctor** `getEnumConstants()`
- **method** `new ObjectArrayList()`
- **ctor** `rawGet(executionContext)`
- **method** `E rawGet(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, Class<E> clazz, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, Class<E> clazz, @Nonnull E defaultValue, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **method** `void validate(ExecutionContext context)`  
  _public_
- **ctor** `validateEnumRelations(executionContext, value)`
- **method** `void validateEnumRelations(ExecutionContext context, E value)`  
  _private_

