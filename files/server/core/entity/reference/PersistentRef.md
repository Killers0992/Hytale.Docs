# server/core/entity/reference/PersistentRef.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/reference/PersistentRef.java`

## Types

### class `PersistentRef`

```java
public class PersistentRef
```

#### Fields

- `BuilderCodec<PersistentRef> CODEC`  
  _final_
- `return null`
- `Ref<EntityStore> reference`  
  _protected_
- `return true`
- `UUID uuid`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **method** `Ref<EntityStore> getEntity(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getRefFromUUID(this.uuid)`
- **method** `UUID getUuid()`  
  _public_
- **ctor** `getUuid()`
- **method** `boolean isValid()`  
  _public_
- **ctor** `return(this.uuid != null)`
- **method** `void setEntity(Ref<EntityStore> ref, UUID uuid)`  
  _public_
- **method** `void setEntity(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void setUuid(UUID uuid)`  
  _public_
- **method** `boolean validateEntityReference(Ref<EntityStore> ref, ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_

