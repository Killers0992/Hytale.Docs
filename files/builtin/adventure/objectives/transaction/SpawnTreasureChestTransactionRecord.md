# builtin/adventure/objectives/transaction/SpawnTreasureChestTransactionRecord.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/transaction/SpawnTreasureChestTransactionRecord.java`

## Types

### class `SpawnTreasureChestTransactionRecord`

```java
public class SpawnTreasureChestTransactionRecord extends TransactionRecord /* */
```

#### Fields

- `Vector3i blockPosition`  
  _protected_
- `BlockState blockState`
- `BuilderCodec<SpawnTreasureChestTransactionRecord> CODEC`  
  _final_
- `return true`
- `World world`
- `WorldChunk worldChunk`
- `UUID worldUUID`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void complete()`  
  _public_
- **ctor** `getState(this.blockPosition.x, this.blockPosition.y, this.blockPosition.z)`
- **ctor** `getWorld(this.worldUUID)`
- **method** `void revert()`  
  _public_
- **ctor** `setOpened(true)`
- **method** `boolean shouldBeSerialized()`  
  _public_
- **method** `public SpawnTreasureChestTransactionRecord(UUID worldUUID, Vector3i blockPosition)`
- **method** `protected SpawnTreasureChestTransactionRecord()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `void unload()`  
  _public_

