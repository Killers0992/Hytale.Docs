# server/core/command/system/AbbreviationMap$AbbreviationMapBuilder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/AbbreviationMap$AbbreviationMapBuilder.java`

## Types

### class `AbbreviationMapBuilder`

```java
public class AbbreviationMapBuilder
```

#### Fields

- `Value> abbreviationMap`
- `Value existingAbbreviationValue`
- `int i`
- `Value> keys`
- `String substring`
- `return this`

#### Methods / Constructors

- **method** `void appendAbbreviation(@Nonnull String key, @Nonnull Value value, @Nonnull Map<String, Value> map)`  
  _private_
- **method** `AbbreviationMap<Value> build()`  
  _public_
- **ctor** `for(int i = 1; i < key.length()`
- **ctor** `get(substring)`
- **ctor** `if(existingAbbreviationValue == null)`
- **method** `new IllegalArgumentException("Cannot have values with the same key in AbbreviationMap: " + key)`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `AbbreviationMapBuilder<Value> put(@Nonnull String key, @Nonnull Value value)`  
  _public_
- **ctor** `put(key, value)`
- **ctor** `put(substring, value)`
- **ctor** `put(substring, null)`
- **ctor** `removeIf(Objects::isNull)`
- **ctor** `trim()`

