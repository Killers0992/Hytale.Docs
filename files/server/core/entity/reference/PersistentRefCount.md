# server/core/entity/reference/PersistentRefCount.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/reference/PersistentRefCount.java`

## Types

### class `PersistentRefCount`

```java
public class PersistentRefCount implements Component<EntityStore> /* */
```

#### Fields

- `BuilderCodec<PersistentRefCount> CODEC`  
  _final_
- `PersistentRefCount ref`
- `return ref`
- `int refCount`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `int get()`  
  _public_
- **method** `PersistentRefCount> getComponentType()`
- **ctor** `getPersistentRefCountComponentType()`
- **ctor** `if(this.refCount >= Integer.MAX_VALUE)`
- **method** `void increment()`  
  _public_
- **method** `new PersistentRefCount()`

