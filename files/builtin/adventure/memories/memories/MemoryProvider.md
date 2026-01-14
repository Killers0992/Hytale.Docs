# builtin/adventure/memories/memories/MemoryProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/memories/MemoryProvider.java`

## Types

### class `MemoryProvider`

```java
abstract class MemoryProvider extends Memory> /* */
```

#### Fields

- `BuilderCodec<T> codec`  
  _final_
- `double defaultRadius`  
  _final_
- `String id`  
  _final_

#### Methods / Constructors

- **method** `Set<Memory>> getAllMemories()`
- **method** `BuilderCodec<T> getCodec()`  
  _public_
- **method** `double getCollectionRadius()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getOrDefault(this.id, this.defaultRadius)`
- **method** `public MemoryProvider(String id, BuilderCodec<T> codec, double defaultRadius)`

