# builtin/hytalegenerator/material/FluidMaterial.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/material/FluidMaterial.java`

## Types

### class `FluidMaterial`

```java
public class FluidMaterial
```

#### Fields

- `return false`
- `int fluidId`  
  _final_
- `byte fluidLevel`  
  _final_
- `MaterialCache materialCache`  
  _final_
- `FluidMaterial that`

#### Methods / Constructors

- **method** `return contentHash(this.fluidId, this.fluidLevel)`
- **method** `int contentHash(int blockId, byte fluidLevel)`  
  _static_
- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `FluidMaterial(@Nonnull MaterialCache materialCache, int fluidId, byte fluidLevel)`
- **method** `MaterialCache getVoxelCache()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(o instanceof FluidMaterial)`
- **method** `String toString()`  
  _public_

