# server/core/prefab/selection/buffer/impl/PrefabBuffer$BlockMaskConstants.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/prefab/selection/buffer/impl/PrefabBuffer$BlockMaskConstants.java`

## Types

### interface `BlockMaskConstants`

```java
public interface BlockMaskConstants
```

#### Fields

- `int bytes`
- `return bytes`
- `int FLUID_IS_BYTE`  
  _final_
- `int FLUID_IS_INT`  
  _final_
- `int FLUID_IS_SHORT`  
  _final_
- `int FLUID_MASK`  
  _final_
- `int HAS_CHANCE`  
  _final_
- `int HAS_COMPONENTS`  
  _final_
- `int HAS_FILLER`  
  _final_
- `int HAS_ROTATION`  
  _final_
- `int ID_IS_BYTE`  
  _final_
- `int ID_IS_INT`  
  _final_
- `int ID_IS_SHORT`  
  _final_
- `int ID_MASK`  
  _final_
- `int mask`
- `return mask`
- `int OFFSET_IS_BYTE`  
  _final_
- `int OFFSET_IS_INT`  
  _final_
- `int OFFSET_IS_SHORT`  
  _final_
- `int OFFSET_MASK`  
  _final_
- `int SUPPORT_MASK`  
  _final_
- `int SUPPORT_OFFSET`  
  _final_

#### Methods / Constructors

- **ctor** `getBlockBytes(mask)`
- **method** `int getBlockBytes(int mask)`  
  _static_
- **method** `int getBlockMask(int blockBytes, int fluidBytes, boolean chance, int offsetBytes, @Nullable Holder<ChunkStore> holder, byte supportValue, int rotation, int filler)`  
  _static_
- **ctor** `getFluidBytes(mask)`
- **method** `int getFluidBytes(int mask)`  
  _static_
- **ctor** `getOffsetBytes(mask)`
- **method** `int getOffsetBytes(int mask)`  
  _static_
- **method** `int getSkipBytes(int mask)`  
  _static_
- **method** `int getSupportValue(int mask)`  
  _static_
- **method** `boolean hasChance(int mask)`  
  _static_
- **method** `boolean hasComponents(int mask)`  
  _static_
- **method** `boolean hasFiller(int mask)`  
  _static_
- **method** `boolean hasRotation(int mask)`  
  _static_
- **ctor** `if(filler != 0)`
- **ctor** `if(rotation != 0)`
- **ctor** `switch(blockBytes)`
- **ctor** `switch(offsetBytes)`
- **ctor** `switch(fluidBytes)`
- **ctor** `switch(mask & 0x3)`
- **ctor** `switch(mask & 0x18)`
- **ctor** `switch(mask & 0xC0)`

