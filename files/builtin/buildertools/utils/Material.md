# builtin/buildertools/utils/Material.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/utils/Material.java`

## Types

### class `Material`

```java
final class Material
```

#### Fields

- `BlockType block`
- `BlockPattern.BlockEntry blockEntry`
- `BlockPattern.BlockEntry blockEntry`
- `int blockId`  
  _final_
- `int blockId`
- `int blockId`
- `Material EMPTY`  
  _final_
- `return EMPTY`
- `return EMPTY`
- `return EMPTY`
- `return false`
- `Fluid fluid`
- `int fluidId`  
  _final_
- `FluidPatternHelper.FluidInfo fluidInfo`
- `FluidPatternHelper.FluidInfo fluidInfo`
- `FluidPatternHelper.FluidInfo fluidInfo1`
- `byte fluidLevel`  
  _final_
- `int i`
- `return null`
- `Material other`
- `int rotation`  
  _final_
- `String rotStr`
- `return true`

#### Methods / Constructors

- **method** `Material block(int blockId)`  
  _static_
- **method** `return block(blockId, 0)`
- **method** `Material block(int blockId, int rotation)`  
  _static_
- **method** `return block(blockId)`
- **method** `boolean equals(Object obj)`  
  _public_
- **method** `Material fluid(int fluidId, byte fluidLevel)`  
  _static_
- **method** `Material fromKey(@Nonnull String key)`  
  _static_
- **method** `Material fromPattern(@Nonnull BlockPattern pattern, @Nonnull Random random)`  
  _static_
- **ctor** `getAsset(this.fluidId)`
- **ctor** `getAsset(this.blockId)`
- **method** `int getBlockId()`  
  _public_
- **method** `int getFluidId()`  
  _public_
- **ctor** `getFluidInfo(key)`
- **method** `byte getFluidLevel()`  
  _public_
- **ctor** `getIndex(key)`
- **method** `int getRotation()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `boolean hasRotation()`  
  _public_
- **ctor** `if(blockId == 0)`
- **ctor** `if(fluidId == 0)`
- **ctor** `if(blockEntry != null)`
- **ctor** `if(fluidInfo1 != null)`
- **ctor** `if(i != Integer.MIN_VALUE)`
- **ctor** `if(fluidInfo != null)`
- **ctor** `if(blockId != Integer.MIN_VALUE)`
- **ctor** `if(obj instanceof Material)`
- **ctor** `if(blockEntry != null)`
- **ctor** `if(fluidInfo != null)`
- **ctor** `if(blockId != Integer.MIN_VALUE)`
- **method** `boolean isBlock()`  
  _public_
- **method** `boolean isEmpty()`  
  _public_
- **method** `boolean isFluid()`  
  _public_
- **method** `private Material(int blockId, int fluidId, byte fluidLevel, int rotation)`
- **method** `new Material(0, fluidId, fluidLevel, 0)`
- **ctor** `nextBlockTypeKey(random)`
- **ctor** `return(this.fluidId != 0)`
- **ctor** `return(this.blockId != 0 && this.fluidId == 0)`
- **ctor** `return(this.blockId == 0 && this.fluidId == 0)`
- **ctor** `return(this.rotation != 0)`
- **ctor** `return(this.blockId == other.blockId && this.fluidId == other.fluidId && this.fluidLevel == other.fluidLevel && this.rotation == other.rotation)`
- **method** `String toString()`  
  _public_
- **ctor** `tryParseBlockTypeKey(key)`

