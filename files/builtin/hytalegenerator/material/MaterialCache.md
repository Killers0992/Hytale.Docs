# builtin/hytalegenerator/material/MaterialCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/material/MaterialCache.java`

## Types

### class `MaterialCache`

```java
public class MaterialCache
```

#### Fields

- `SolidMaterial BEDROCK`  
  _final_
- `int blockId`
- `Material EMPTY`  
  _final_
- `SolidMaterial EMPTY_AIR`  
  _final_
- `FluidMaterial EMPTY_FLUID`  
  _final_
- `SolidMaterial FLUID_WATER`  
  _final_
- `int fluidId`
- `FluidMaterial fluidMaterial`
- `return fluidMaterial`
- `return fluidMaterial`
- `int hash`
- `int hash`
- `int hash`
- `int hash`
- `int hash`
- `FluidMaterial> hashToFluidMap`
- `Material> hashToMaterialMap`
- `SolidMaterial> hashToSolidMap`
- `Fluid key`
- `Fluid key`
- `BlockType key`
- `byte level`
- `Material material`
- `return material`
- `return material`
- `PrefabRotation prefabRotation`
- `SolidMaterial ROCK_MARBLE`  
  _final_
- `SolidMaterial ROCK_QUARTZITE`  
  _final_
- `SolidMaterial ROCK_SHALE`  
  _final_
- `SolidMaterial ROCK_STONE`  
  _final_
- `int rotatedFiller`
- `int rotatedRotation`
- `SolidMaterial rotatedSolidMaterial`
- `return rotatedSolidMaterial`
- `return rotatedSolidMaterial`
- `SolidMaterial SOIL_DIRT`  
  _final_
- `SolidMaterial SOIL_GRASS`  
  _final_
- `SolidMaterial SOIL_GRAVEL`  
  _final_
- `SolidMaterial SOIL_MUD`  
  _final_
- `SolidMaterial SOIL_NEEDLES`  
  _final_
- `SolidMaterial solidMaterial`
- `return solidMaterial`
- `return solidMaterial`
- `SolidMaterial solidMaterial`
- `return solidMaterial`
- `return solidMaterial`
- `FluidMaterial UNKNOWN_FLUID`  
  _final_

#### Methods / Constructors

- **ctor** `contentHash(fluidId, level)`
- **ctor** `contentHash(blockId, 0, 0, 0, null)`
- **ctor** `contentHash(solidMaterial.blockId, solidMaterial.support, rotatedRotation, rotatedFiller, solidMaterial.holder)`
- **ctor** `contentHash(blockId, support, rotation, filler, holder)`
- **method** `new FluidMaterial(this, fluidId, level)`
- **ctor** `fromRotation(rotation)`
- **ctor** `fromString(solidString)`
- **ctor** `getAsset(fluidString)`
- **ctor** `getAsset(fluidId)`
- **ctor** `getFiller(solidMaterial.filler)`
- **method** `FluidMaterial getFluidMaterial(@Nonnull String fluidString)`  
  _public_
- **method** `FluidMaterial getFluidMaterial(int fluidId, byte level)`  
  _public_
- **ctor** `getIndex(fluidString)`
- **ctor** `getMaterial(this.EMPTY_AIR, this.EMPTY_FLUID)`
- **method** `Material getMaterial(@Nonnull SolidMaterial solidMaterial, @Nonnull FluidMaterial fluidMaterial)`  
  _public_
- **ctor** `getMaxFluidLevel()`
- **method** `return getOrRegisterFluid(fluidId, level)`
- **method** `return getOrRegisterFluid(fluidId, level)`
- **method** `FluidMaterial getOrRegisterFluid(int fluidId, byte level)`  
  _private_
- **ctor** `getRotation(solidMaterial.rotation)`
- **ctor** `getSolidMaterial("Empty_Air")`
- **ctor** `getSolidMaterial("Rock_Stone")`
- **ctor** `getSolidMaterial("Soil_Grass")`
- **ctor** `getSolidMaterial("Soil_Dirt")`
- **ctor** `getSolidMaterial("Soil_Mud")`
- **ctor** `getSolidMaterial("Soil_Needles")`
- **ctor** `getSolidMaterial("Soil_Gravel")`
- **ctor** `getSolidMaterial("Rock_Quartzite")`
- **ctor** `getSolidMaterial("Rock_Marble")`
- **ctor** `getSolidMaterial("Rock_Shale")`
- **ctor** `getSolidMaterial("Fluid_Water")`
- **ctor** `getSolidMaterial("Rock_Volcanic")`
- **method** `SolidMaterial getSolidMaterial(@Nonnull String solidString)`  
  _public_
- **method** `SolidMaterial getSolidMaterial(int blockId, int support, int rotation, int filler, @Nullable Holder<ChunkStore> holder)`  
  _public_
- **method** `SolidMaterial getSolidMaterialRotatedY(@Nonnull SolidMaterial solidMaterial, Rotation rotation)`  
  _public_
- **ctor** `hashCode(solidMaterial, fluidMaterial)`
- **ctor** `if(material == null)`
- **ctor** `if(key != null)`
- **ctor** `if(key == null)`
- **ctor** `if(fluidMaterial != null)`
- **ctor** `if(key != null)`
- **ctor** `if(solidMaterial != null)`
- **ctor** `if(rotatedSolidMaterial != null)`
- **ctor** `if(solidMaterial != null)`
- **method** `new Material(solidMaterial, fluidMaterial)`
- **method** `public MaterialCache()`
- **ctor** `println("Attempted to register an invalid block ID " + blockId + ": using Empty_Air instead.")`
- **ctor** `println("Attempted to register an invalid block ID " + blockId + ": using Empty_Air instead.")`
- **method** `new SolidMaterial(this, blockId, 0, 0, 0, null)`
- **method** `new SolidMaterial(this, solidMaterial.blockId, solidMaterial.support, rotatedRotation, rotatedFiller, solidMaterial.holder)`
- **method** `new SolidMaterial(this, blockId, support, rotation, filler, holder)`
- **ctor** `warning("Attempted to register an invalid Fluid " + fluidString + ", using Unknown instead.")`
- **ctor** `warning("Attempted to register an invalid Fluid " + fluidId + ", using Unknown instead.")`

