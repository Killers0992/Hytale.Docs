# builtin/adventure/farming/config/modifiers/LightLevelGrowthModifierAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/config/modifiers/LightLevelGrowthModifierAsset.java`

## Types

### class `LightLevelGrowthModifierAsset`

```java
public class LightLevelGrowthModifierAsset extends GrowthModifierAsset /* */
```

#### Fields

- `boolean active`
- `ArtificialLight artificialLight`  
  _protected_
- `ArtificialLight artificialLight`
- `BlockSection blockSection`
- `Range blue`  
  _protected_
- `byte blueLight`
- `Range blueRange`
- `BuilderCodec<LightLevelGrowthModifierAsset> CODEC`  
  _final_
- `BuilderCodec<ArtificialLight> CODEC`  
  _final_
- `double daylight`
- `Range green`  
  _protected_
- `byte greenLight`
- `Range greenRange`
- `short lightRaw`
- `boolean onlySunlight`
- `Rangef range`
- `Range red`  
  _protected_
- `byte redLight`
- `Range redRange`
- `boolean requireBoth`  
  _protected_
- `byte skyLight`
- `Rangef sunlight`  
  _protected_
- `double sunlightFactor`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `boolean checkArtificialLight(byte red, byte green, byte blue)`  
  _protected_
- **method** `boolean checkSunLight(WorldTimeResource worldTimeResource, byte sky)`  
  _protected_
- **method** `ArtificialLight getArtificialLight()`  
  _public_
- **ctor** `getBlue()`
- **method** `Range getBlue()`  
  _public_
- **method** `double getCurrentGrowthMultiplier(CommandBuffer<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z, boolean initialTick)`  
  _public_
- **ctor** `getCurrentGrowthMultiplier(commandBuffer, sectionRef, blockRef, x, y, z, initialTick)`
- **ctor** `getGreen()`
- **method** `Range getGreen()`  
  _public_
- **ctor** `getLightRaw(x, y, z)`
- **ctor** `getLightValue(lightRaw, 0)`
- **ctor** `getLightValue(lightRaw, 1)`
- **ctor** `getLightValue(lightRaw, 2)`
- **ctor** `getLightValue(lightRaw, 3)`
- **ctor** `getRed()`
- **method** `Range getRed()`  
  _public_
- **method** `Rangef getSunlight()`  
  _public_
- **ctor** `getSunlightFactor()`
- **ctor** `if(this.requireBoth)`
- **ctor** `if(active)`
- **ctor** `if(onlySunlight && initialTick)`
- **method** `boolean isInRange(@Nonnull Range range, int value)`  
  _static_
- **method** `boolean isRequireBoth()`  
  _public_
- **ctor** `return(range.min <= daylight && daylight <= range.max)`
- **ctor** `return(range.min <= value && value <= range.max)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_

### class `ArtificialLight`

```java
static class ArtificialLight
```

#### Fields

- `Range blue`  
  _protected_
- `BuilderCodec<ArtificialLight> CODEC`  
  _final_
- `Range green`  
  _protected_
- `Range red`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Range getBlue()`  
  _public_
- **method** `Range getGreen()`  
  _public_
- **method** `Range getRed()`  
  _public_
- **method** `String toString()`  
  _public_

