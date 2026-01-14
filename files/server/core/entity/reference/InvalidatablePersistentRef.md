# server/core/entity/reference/InvalidatablePersistentRef.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/reference/InvalidatablePersistentRef.java`

## Types

### class `InvalidatablePersistentRef`

```java
public class InvalidatablePersistentRef extends PersistentRef /* */
```

#### Fields

- `BuilderCodec<InvalidatablePersistentRef> CODEC`  
  _final_
- `int refCount`  
  _protected_
- `PersistentRefCount refCount`
- `PersistentRefCount refCount`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `get()`
- **method** `int getRefCount()`  
  _public_
- **ctor** `if(refCount == null)`
- **method** `new PersistentRefCount()`
- **method** `void setEntity(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setEntity(ref, componentAccessor)`
- **method** `void setRefCount(int refCount)`  
  _public_
- **method** `boolean validateEntityReference(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_

