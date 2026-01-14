# server/worldgen/loader/context/FileContext$Registry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/context/FileContext$Registry.java`

## Types

### class `Registry`

```java
public class Registry implements Iterable<Map.Entry<String, T>> /* */
```

#### Fields

- `T> backing`
- `String registryName`  
  _final_
- `T value`
- `return value`

#### Methods / Constructors

- **method** `boolean contains(String name)`  
  _public_
- **ctor** `containsKey(name)`
- **method** `T get(String name)`  
  _public_
- **ctor** `get(name)`
- **method** `String getName()`  
  _public_
- **method** `T>> iterator()`
- **ctor** `iterator()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **ctor** `put(name, biome)`
- **method** `void register(String name, T biome)`  
  _public_
- **method** `public Registry(String name)`
- **method** `int size()`  
  _public_
- **ctor** `size()`

