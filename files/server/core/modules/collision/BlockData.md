# server/core/modules/collision/BlockData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/BlockData.java`

## Types

### class `BlockData`

```java
public class BlockData
```

#### Fields

- `BlockBoundingBoxes blockBoundingBoxes`  
  _protected_
- `int blockId`  
  _protected_
- `BlockType blockType`  
  _protected_
- `String blockTypeKey`  
  _protected_
- `int collisionMaterials`  
  _protected_
- `int filler`  
  _protected_
- `double fillHeight`  
  _protected_
- `Fluid fluid`  
  _protected_
- `Fluid fluid`
- `int fluidId`  
  _protected_
- `String fluidKey`  
  _protected_
- `int rotation`  
  _protected_

#### Methods / Constructors

- **method** `void assign(@Nonnull BlockData other)`  
  _public_
- **method** `void clear()`  
  _public_
- **method** `BlockBoundingBoxes getBlockBoundingBoxes()`  
  _public_
- **method** `int getBlockDamage()`  
  _public_
- **method** `BlockType getBlockType()`  
  _public_
- **method** `int getCollisionMaterials()`  
  _public_
- **ctor** `getDamageToEntities()`
- **method** `double getFillHeight()`  
  _public_
- **ctor** `getFluid()`
- **method** `Fluid getFluid()`  
  _public_
- **method** `int getFluidId()`  
  _public_
- **method** `int getSubmergeDamage()`  
  _public_
- **method** `boolean isFiller()`  
  _public_
- **method** `boolean isTrigger()`  
  _public_
- **ctor** `isTrigger()`
- **method** `int originX(int x)`  
  _public_
- **method** `int originY(int y)`  
  _public_
- **method** `int originZ(int z)`  
  _public_
- **ctor** `return(this.filler != 0)`
- **ctor** `unpackX(this.filler)`
- **ctor** `unpackY(this.filler)`
- **ctor** `unpackZ(this.filler)`

