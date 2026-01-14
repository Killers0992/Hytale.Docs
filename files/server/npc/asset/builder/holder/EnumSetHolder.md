# server/npc/asset/builder/holder/EnumSetHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/EnumSetHolder.java`

## Types

### class `EnumSetHolder`

```java
public class EnumSetHolder extends Enum<E>> /* */ extends ArrayHolder /* */
```

#### Fields

- `Class<E> clazz`  
  _private_
- `E[] enumConstants`  
  _private_
- `EnumSet<E> value`  
  _private_
- `EnumSet<E> value`
- `return value`

#### Methods / Constructors

- **method** `public EnumSetHolder()`
- **ctor** `get(context)`
- **method** `EnumSet<E> get(ExecutionContext executionContext)`  
  _public_
- **ctor** `getEnumConstants()`
- **ctor** `getEnumConstants()`
- **ctor** `rawGet(executionContext)`
- **method** `EnumSet<E> rawGet(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, Class<E> clazz, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, 0, 2147483647, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, @Nonnull EnumSet<E> defaultValue, Class<E> clazz, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `super(ValueType.STRING_ARRAY)`
- **method** `void validate(ExecutionContext context)`  
  _public_

