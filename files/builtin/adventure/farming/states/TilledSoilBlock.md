# builtin/adventure/farming/states/TilledSoilBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/states/TilledSoilBlock.java`

## Types

### class `TilledSoilBlock`

```java
public class TilledSoilBlock implements Component<ChunkStore> /* */
```

#### Fields

- `BuilderCodec<TilledSoilBlock> CODEC`  
  _final_
- `Instant decayTime`  
  _protected_
- `boolean externalWater`  
  _protected_
- `boolean fertilized`  
  _protected_
- `boolean planted`  
  _protected_
- `int VERSION`  
  _static_
- `boolean watered`
- `Instant wateredUntil`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `String computeBlockType(Instant gameTime, BlockType type)`  
  _public_
- **ctor** `get("WateredUntil")`
- **ctor** `getBlockKeyForState("Fertilized_Watered")`
- **ctor** `getBlockKeyForState("Fertilized")`
- **ctor** `getBlockKeyForState("Watered")`
- **ctor** `getBlockKeyForState("default")`
- **method** `TilledSoilBlock> getComponentType()`
- **method** `Instant getDecayTime()`  
  _public_
- **ctor** `getTiledSoilBlockComponentType()`
- **method** `Instant getWateredUntil()`  
  _public_
- **method** `boolean hasExternalWater()`  
  _public_
- **ctor** `if(this.fertilized && watered)`
- **ctor** `if(this.fertilized)`
- **ctor** `if(watered)`
- **method** `boolean isFertilized()`  
  _public_
- **method** `boolean isPlanted()`  
  _public_
- **method** `void setDecayTime(@Nullable Instant decayTime)`  
  _public_
- **method** `void setExternalWater(boolean externalWater)`  
  _public_
- **method** `void setFertilized(boolean fertilized)`  
  _public_
- **method** `void setPlanted(boolean planted)`  
  _public_
- **method** `void setWateredUntil(@Nullable Instant wateredUntil)`  
  _public_
- **method** `public TilledSoilBlock()`
- **method** `public TilledSoilBlock(boolean planted, boolean fertilized, boolean externalWater, Instant wateredUntil, Instant decayTime)`
- **method** `new TilledSoilBlock(this.planted, this.fertilized, this.externalWater, this.wateredUntil, this.decayTime)`
- **method** `String toString()`  
  _public_

