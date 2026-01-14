# server/core/asset/type/blocktype/config/BlockGathering.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/BlockGathering.java`

## Types

### class `BlockGathering`

```java
public class BlockGathering implements NetworkSerializable<BlockGathering> /* */
```

#### Fields

- `BlockBreakingDropType breaking`  
  _protected_
- `BuilderCodec<BlockGathering> CODEC`  
  _final_
- `BuilderCodec<BlockToolData> CODEC`  
  _final_
- `String dropListId`  
  _protected_
- `HarvestingDropType harvest`  
  _protected_
- `String itemId`  
  _protected_
- `BlockGathering packet`
- `return packet`
- `PhysicsDropType physics`  
  _protected_
- `SoftBlockDropType soft`  
  _protected_
- `String stateId`  
  _protected_
- `BlockToolData> toolData`
- `BlockToolData[] toolDataRaw`  
  _protected_
- `String typeId`  
  _protected_
- `boolean useDefaultDropWhenPlaced`  
  _protected_

#### Methods / Constructors

- **ctor** `afterDecode(g -> { if (g.toolDataRaw != null)`
- **method** `new BlockGathering()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `emptyMap()`
- **method** `BlockBreakingDropType getBreaking()`  
  _public_
- **method** `String getDropListId()`  
  _public_
- **method** `HarvestingDropType getHarvest()`  
  _public_
- **method** `String getItemId()`  
  _public_
- **method** `PhysicsDropType getPhysics()`  
  _public_
- **method** `SoftBlockDropType getSoft()`  
  _public_
- **method** `String getStateId()`  
  _public_
- **method** `BlockToolData> getToolData()`
- **method** `String getTypeId()`  
  _public_
- **method** `boolean isHarvestable()`  
  _public_
- **method** `boolean isSoft()`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `return(this.harvest != null)`
- **ctor** `return(this.soft != null)`
- **method** `boolean shouldUseDefaultDropWhenPlaced()`  
  _public_
- **method** `BlockGathering toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

### class `BlockToolData`

```java
static class BlockToolData
```

#### Fields

- `BuilderCodec<BlockToolData> CODEC`  
  _final_
- `String dropListId`  
  _protected_
- `String itemId`  
  _protected_
- `String stateId`  
  _protected_
- `String typeId`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getDropListId()`  
  _public_
- **method** `String getItemId()`  
  _public_
- **method** `String getStateId()`  
  _public_
- **method** `String getTypeId()`  
  _public_

