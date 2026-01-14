# server/npc/corecomponents/BlockTarget.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/BlockTarget.java`

## Types

### class `BlockTarget`

```java
public class BlockTarget
```

#### Fields

- `int chunkChangeRevision`  
  _private_
- `int foundBlockType`  
  _private_
- `Vector3d position`  
  _final_
- `ResourceView reservationHolder`  
  _private_

#### Methods / Constructors

- **ctor** `assign(Vector3d.MIN)`
- **method** `int getChunkChangeRevision()`  
  _public_
- **method** `int getFoundBlockType()`  
  _public_
- **method** `Vector3d getPosition()`  
  _public_
- **ctor** `if(this.reservationHolder != null)`
- **method** `boolean isActive()`  
  _public_
- **method** `void reset(@Nonnull NPCEntity parent)`  
  _public_
- **ctor** `return(this.foundBlockType >= 0)`
- **method** `void setChunkChangeRevision(int chunkChangeRevision)`  
  _public_
- **method** `void setFoundBlockType(int foundBlockType)`  
  _public_
- **method** `void setReservationHolder(ResourceView resourceView)`  
  _public_
- **method** `new Vector3d(Vector3d.MIN)`

