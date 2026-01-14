# server/core/asset/type/fluid/DefaultFluidTicker$FluidCollisionConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/fluid/DefaultFluidTicker$FluidCollisionConfig.java`

## Types

### class `FluidCollisionConfig`

```java
public class FluidCollisionConfig
```

#### Fields

- `String blockToPlace`  
  _private_
- `int blockToPlaceIndex`  
  _private_
- `BuilderCodec<FluidCollisionConfig> CODEC`  
  _final_
- `boolean placeFluid`  
  _public_
- `String soundEvent`  
  _private_
- `int soundEventIndex`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getBlockIdOrUnknown(this.blockToPlace, "Unknown block type %s", new Object[] { this.blockToPlace })`
- **method** `int getBlockToPlaceIndex()`  
  _public_
- **ctor** `getIndex(this.soundEvent)`
- **method** `int getSoundEventIndex()`  
  _public_
- **ctor** `if(this.blockToPlaceIndex == Integer.MIN_VALUE && this.blockToPlace != null)`
- **ctor** `if(this.soundEventIndex == Integer.MIN_VALUE && this.soundEvent != null)`

