# builtin/hytalegenerator/material/SolidMaterial.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/material/SolidMaterial.java`

## Types

### class `SolidMaterial`

```java
public class SolidMaterial
```

#### Fields

- `int blockId`  
  _final_
- `return false`
- `int filler`  
  _final_
- `Holder<ChunkStore> holder`  
  _final_
- `MaterialCache materialCache`  
  _final_
- `int rotation`  
  _final_
- `int support`  
  _final_
- `SolidMaterial that`

#### Methods / Constructors

- **method** `return contentHash(this.blockId, this.support, this.rotation, this.filler, this.holder)`
- **method** `int contentHash(int blockId, int support, int rotation, int filler, @Nullable Holder<ChunkStore> holder)`  
  _static_
- **method** `boolean equals(Object o)`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(o instanceof SolidMaterial)`
- **ctor** `SolidMaterial(@Nonnull MaterialCache materialCache, int blockId, int support, int rotation, int filler, @Nullable Holder<ChunkStore> holder)`
- **method** `String toString()`  
  _public_

