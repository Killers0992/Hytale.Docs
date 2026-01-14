# server/flock/StoredFlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/StoredFlock.java`

## Types

### class `StoredFlock`

```java
public class StoredFlock
```

#### Fields

- `Holder[] arrayOfHolder`
- `BuilderCodec<StoredFlock> CODEC`  
  _final_
- `ComponentRegistry.Data<EntityStore> data`
- `Holder<EntityStore> holder`
- `int i`
- `int i`
- `Holder<EntityStore>[] members`  
  _private_
- `ObjectArrayList<Holder<EntityStore>> members`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `StoredFlock storedFlock`
- `return storedFlock`

#### Methods / Constructors

- **ctor** `add(holder)`
- **ctor** `add(ref)`
- **ctor** `addEntity(member, AddReason.LOAD)`
- **ctor** `build()`
- **ctor** `clear()`
- **method** `void clear()`  
  _public_
- **method** `StoredFlock clone()`  
  _public_
- **ctor** `clone()`
- **ctor** `for(int i = 0; i < refs.size()`
- **ctor** `for(Holder<EntityStore> member : this.members)`
- **ctor** `for(int i = 0; i < arrayOfHolder.length; i++)`
- **ctor** `get(i)`
- **ctor** `getData()`
- **method** `boolean hasStoredNPCs()`  
  _public_
- **ctor** `if(ref == null)`
- **ctor** `if(this.members != null)`
- **method** `new ObjectArrayList()`
- **ctor** `removeEntity(ref, RemoveReason.UNLOAD)`
- **method** `void restoreNPCs(@Nonnull List<Ref<EntityStore>> output, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `return(this.members != null)`
- **method** `new StoredFlock()`
- **method** `void storeNPCs(@Nonnull List<Ref<EntityStore>> refs, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `toArray(x$0 -> new Holder[x$0])`
- **method** `String toString()`  
  _public_

