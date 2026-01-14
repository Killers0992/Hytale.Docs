# server/npc/asset/builder/holder/EnumArrayHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/EnumArrayHolder.java`

## Types

### class `EnumArrayHolder`

```java
public class EnumArrayHolder extends Enum<E>> /* */ extends ArrayHolder /* */
```

#### Fields

- `Class<E> clazz`  
  _private_
- `E[] enumConstants`  
  _private_
- `EnumArrayValidator validator`  
  _private_
- `E[] value`  
  _private_
- `E[] value`
- `return value`

#### Methods / Constructors

- **method** `public EnumArrayHolder()`
- **ctor** `get(context)`
- **method** `E[] get(ExecutionContext executionContext)`  
  _public_
- **ctor** `getEnumConstants()`
- **ctor** `rawGet(executionContext)`
- **method** `E[] rawGet(ExecutionContext executionContext)`  
  _public_
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, Class<E> clazz, EnumArrayValidator validator, String name, @Nonnull BuilderParameters builderParameters)`  
  _public_
- **ctor** `readJSON(requiredJsonElement, 0, 2147483647, name, builderParameters)`
- **method** `void resolve(String[] value)`  
  _public_
- **ctor** `super(ValueType.STRING_ARRAY)`
- **method** `void validate(ExecutionContext context)`  
  _public_

