# builtin/adventure/objectives/transaction/SpawnEntityTransactionRecord.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/transaction/SpawnEntityTransactionRecord.java`

## Types

### class `SpawnEntityTransactionRecord`

```java
public class SpawnEntityTransactionRecord extends TransactionRecord /* */
```

#### Fields

- `BuilderCodec<SpawnEntityTransactionRecord> CODEC`  
  _final_
- `Entity entity`
- `UUID entityUUID`  
  _protected_
- `return true`
- `World world`
- `UUID worldUUID`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void complete()`  
  _public_
- **ctor** `getEntity(this.entityUUID)`
- **ctor** `getWorld(this.worldUUID)`
- **ctor** `removeEntity()`
- **ctor** `removeEntity()`
- **method** `void removeEntity()`  
  _private_
- **method** `void revert()`  
  _public_
- **method** `new RuntimeException("Failed to revert record!")`
- **method** `boolean shouldBeSerialized()`  
  _public_
- **method** `public SpawnEntityTransactionRecord(@Nonnull UUID worldUUID, @Nonnull UUID entityUUID)`
- **method** `protected SpawnEntityTransactionRecord()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `void unload()`  
  _public_

