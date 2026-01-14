# server/core/asset/type/blocktype/config/BlockBreakingDropType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/BlockBreakingDropType.java`

## Types

### class `BlockBreakingDropType`

```java
public class BlockBreakingDropType implements NetworkSerializable<BlockBreaking> /* */
```

#### Fields

- `BuilderCodec<BlockBreakingDropType> CODEC`  
  _final_
- `String dropListId`  
  _protected_
- `String gatherType`  
  _protected_
- `String itemId`  
  _protected_
- `BlockBreaking packet`
- `return packet`
- `int quality`  
  _protected_
- `int quantity`  
  _protected_

#### Methods / Constructors

- **method** `new BlockBreaking()`
- **method** `public BlockBreakingDropType(String gatherType, int quality, int quantity, String itemId, String dropListId)`
- **method** `new BlockBreakingDropType(this.gatherType, 0, 0, null, null)`
- **method** `protected BlockBreakingDropType()`
- **ctor** `build()`
- **method** `String getDropListId()`  
  _public_
- **method** `String getGatherType()`  
  _public_
- **method** `String getItemId()`  
  _public_
- **method** `int getQuality()`  
  _public_
- **method** `int getQuantity()`  
  _public_
- **method** `BlockBreaking toPacket()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **method** `BlockBreakingDropType withoutDrops()`  
  _public_

