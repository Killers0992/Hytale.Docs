# server/worldgen/loader/context/FileContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/context/FileContext.java`

## Types

### class `FileContext`

```java
public class FileContext
```

#### Fields

- `T> backing`
- `String ERROR_DUPLICATE_ENTRY`  
  _final_
- `String ERROR_MISSING_ENTRY`  
  _final_
- `Path filepath`  
  _final_
- `int id`  
  _final_
- `String name`  
  _final_
- `T parentContext`  
  _final_
- `String registryName`  
  _final_
- `T value`
- `return value`

#### Methods / Constructors

- **method** `boolean contains(String name)`  
  _public_
- **ctor** `containsKey(name)`
- **method** `public FileContext(int id, String name, Path filepath, T parentContext)`
- **method** `T get(String name)`  
  _public_
- **ctor** `get(name)`
- **method** `int getId()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `T getParentContext()`  
  _public_
- **method** `Path getPath()`  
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

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_DUPLICATE_ENTRY`  
  _final_
- `String ERROR_MISSING_ENTRY`  
  _final_

### class `Registry`

```java
static class Registry implements Iterable<Map.Entry<String, T>>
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

