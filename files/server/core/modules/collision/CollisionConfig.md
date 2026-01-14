# server/core/modules/collision/CollisionConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/CollisionConfig.java`

## Types

### class `CollisionConfig`

```java
public class CollisionConfig
```

#### Fields

- `Box blockBox`  
  _private_
- `boolean blockCanCollide`  
  _public_
- `boolean blockCanTrigger`  
  _public_
- `boolean blockCanTriggerPartial`  
  _public_
- `int blockId`  
  _public_
- `BlockMaterial blockMaterial`  
  _public_
- `int blockMaterialCollisionMask`  
  _private_
- `int blockMaterialMask`  
  _public_
- `BlockType blockType`  
  _public_
- `boolean blockWillDamage`
- `int blockX`  
  _public_
- `int blockY`  
  _public_
- `int blockZ`  
  _public_
- `BlockBoundingBoxes.RotatedVariantBoxes boundingBoxes`  
  _private_
- `int boundingBoxOffsetX`  
  _private_
- `int boundingBoxOffsetY`  
  _private_
- `int boundingBoxOffsetZ`  
  _private_
- `Predicate<CollisionConfig> canCollide`  
  _public_
- `boolean checkDamageBlocks`  
  _public_
- `boolean checkTriggerBlocks`  
  _public_
- `WorldChunk chunk`  
  _private_
- `BlockSection chunkSection`  
  _private_
- `int chunkSectionIndex`  
  _private_
- `Ref<ChunkStore> chunkSectionRef`  
  _private_
- `int chunkX`  
  _private_
- `int chunkX`
- `int chunkY`  
  _private_
- `int chunkY`
- `int chunkZ`  
  _private_
- `int chunkZ`
- `boolean dumpInvalidBlocks`  
  _public_
- `Object extraData1`  
  _public_
- `Object extraData2`  
  _public_
- `int filler`
- `Fluid fluid`  
  _public_
- `int fluidId`  
  _public_
- `byte fluidLevel`  
  _public_
- `FluidSection fluidSection`
- `int INVALID_CHUNK_SECTION_INDEX`  
  _final_
- `int MATERIAL_DAMAGE`  
  _final_
- `int MATERIAL_EMPTY`  
  _final_
- `int MATERIAL_FLUID`  
  _final_
- `int MATERIAL_SET_ANY`  
  _final_
- `int MATERIAL_SET_NONE`  
  _final_
- `int MATERIAL_SOLID`  
  _final_
- `int MATERIAL_SUBMERGED`  
  _final_
- `int newBlockId`
- `BlockType newBlockType`
- `Fluid newFluid`
- `int newFluidId`
- `byte newFluidLevel`
- `int newRotation`
- `boolean oldState`
- `return oldState`
- `int rotation`  
  _public_
- `int sectionIndex`
- `return true`
- `World world`  
  _private_

#### Methods / Constructors

- **method** `new Box()`
- **method** `boolean canCollide(int x, int y, int z)`  
  _public_
- **ctor** `chunkCoordinate(x)`
- **ctor** `chunkCoordinate(y)`
- **ctor** `chunkCoordinate(z)`
- **method** `void clear()`  
  _public_
- **method** `public CollisionConfig()`
- **ctor** `get(Rotation.None, Rotation.None, Rotation.None)`
- **ctor** `get(Rotation.None, Rotation.None, Rotation.None)`
- **ctor** `get(x, y, z)`
- **ctor** `get(Rotation.None, Rotation.None, Rotation.None)`
- **ctor** `get(this.rotation)`
- **ctor** `get(Rotation.None, Rotation.None, Rotation.None)`
- **ctor** `getAsset(newBlockId)`
- **ctor** `getAsset(newFluidId)`
- **method** `Predicate<CollisionConfig> getBlockCollisionPredicate()`  
  _public_
- **method** `Box getBoundingBox()`  
  _public_
- **method** `Box getBoundingBox(int i)`  
  _public_
- **method** `int getBoundingBoxOffsetX()`  
  _public_
- **method** `int getBoundingBoxOffsetY()`  
  _public_
- **method** `int getBoundingBoxOffsetZ()`  
  _public_
- **ctor** `getChunkSectionReference(chunkX, chunkY, chunkZ)`
- **method** `int getCollisionByMaterial()`  
  _public_
- **method** `int getDetailCount()`  
  _public_
- **ctor** `getFiller(x, y, z)`
- **ctor** `getFluidId(this.blockX, this.blockY, this.blockZ)`
- **ctor** `getFluidLevel(this.blockX, this.blockY, this.blockZ)`
- **ctor** `getMaterial()`
- **ctor** `getMaxFluidLevel()`
- **ctor** `getRotationIndex(x, y, z)`
- **ctor** `getSectionAtIndex(sectionIndex)`
- **ctor** `if(this.blockId == 0 && this.fluidId != 0 && this.fluid != null)`
- **ctor** `if(damageColliding)`
- **ctor** `if(this.world != world)`
- **ctor** `if(this.chunk == null || this.chunkSectionRef == null)`
- **ctor** `if(this.chunkSection == null || this.chunkSectionIndex != sectionIndex)`
- **ctor** `if(sectionIndex >= 0 && this.chunkSectionIndex < 10)`
- **ctor** `if(this.chunkSection == null)`
- **ctor** `if(fluidSection != null)`
- **ctor** `if(newBlockId == this.blockId && this.rotation == newRotation && this.fluidId == newFluidId && this.fluidLevel == newFluidLevel)`
- **ctor** `if(this.blockMaterial == BlockMaterial.Empty)`
- **ctor** `if(this.boundingBoxes == null)`
- **ctor** `indexSection(y)`
- **method** `boolean isCheckDamageBlocks()`  
  _public_
- **method** `boolean isCheckTriggerBlocks()`  
  _public_
- **method** `boolean isCollidingWithDamageBlocks()`  
  _public_
- **ctor** `isCollidingWithDamageBlocks()`
- **ctor** `return(this.blockCanCollide || this.blockCanTrigger)`
- **ctor** `return(this.blockCanCollide || this.blockCanTrigger)`
- **ctor** `return(this.blockCanCollide || this.blockCanTrigger)`
- **ctor** `return(this.blockCanCollide || this.blockCanTrigger)`
- **method** `void setCheckDamageBlocks(boolean checkDamageBlocks)`  
  _public_
- **method** `void setCheckTriggerBlocks(boolean checkTriggerBlocks)`  
  _public_
- **method** `boolean setCollideWithDamageBlocks(boolean damageColliding)`  
  _public_
- **ctor** `setCollideWithDamageBlocks(true)`
- **method** `void setCollisionByMaterial(int collidingMaterials)`  
  _public_
- **ctor** `setCollisionByMaterial(4)`
- **ctor** `setDefaultBlockCollisionPredicate()`
- **method** `void setDefaultBlockCollisionPredicate()`  
  _public_
- **method** `void setDefaultCollisionBehaviour()`  
  _public_
- **method** `void setWorld(World world)`  
  _public_
- **ctor** `setWorld(null)`
- **ctor** `test(this)`
- **ctor** `unpackX(filler)`
- **ctor** `unpackY(filler)`
- **ctor** `unpackZ(filler)`

