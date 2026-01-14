# server/worldgen/container/FadeContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/FadeContainer.java`

## Types

### class `FadeContainer`

```java
public class FadeContainer
```

#### Fields

- `return d`
- `double fadeHeightmap`  
  _final_
- `double maskFadeLength`  
  _final_
- `double maskFadeStart`  
  _final_
- `double maskFadeSum`  
  _final_
- `double NO_FADE_HEIGHTMAP`  
  _final_
- `double terrainFadeLength`  
  _final_
- `double terrainFadeStart`  
  _final_
- `double terrainFadeSum`  
  _final_

#### Methods / Constructors

- **method** `public FadeContainer(double maskFadeStart, double maskFadeLength, double terrainFadeStart, double terrainFadeLength, double fadeHeightmap)`
- **method** `return getFactor(result, this.maskFadeStart, this.maskFadeLength)`
- **method** `return getFactor(result, this.terrainFadeStart, this.terrainFadeLength)`
- **method** `double getFactor(@Nonnull ZoneGeneratorResult result, double distanceFromBorder, double gradientWidth)`  
  _public_
- **method** `double getFadeHeightmap()`  
  _public_
- **method** `double getHeightFadeLength()`  
  _public_
- **method** `double getHeightFadeStart()`  
  _public_
- **method** `double getHeightFadeSum()`  
  _public_
- **method** `double getMaskFactor(@Nonnull ZoneGeneratorResult result)`  
  _public_
- **method** `double getMaskFadeLength()`  
  _public_
- **method** `double getMaskFadeStart()`  
  _public_
- **method** `double getMaskFadeSum()`  
  _public_
- **method** `double getTerrainFactor(@Nonnull ZoneGeneratorResult result)`  
  _public_
- **method** `double limit(double d)`  
  _static_
- **ctor** `return(this.fadeHeightmap != Double.NEGATIVE_INFINITY)`
- **method** `boolean shouldFade()`  
  _public_
- **method** `String toString()`  
  _public_

