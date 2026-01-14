# builtin/hytalegenerator/fields/noise/CellNoiseField.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/fields/noise/CellNoiseField.java`

## Types

### class `CellNoiseField`

```java
public class CellNoiseField extends NoiseField /* */
```

#### Fields

- `FastNoiseLite cellNoise`  
  _private_
- `boolean doDomainWarp`  
  _private_
- `float frequency`
- `float frequency`
- `FastNoiseLite.Vector3 point`
- `FastNoiseLite.Vector3 point`
- `FastNoiseLite.Vector2 point`
- `double scaleX`  
  _private_
- `double scaleY`  
  _private_
- `double scaleZ`  
  _private_
- `int seed`  
  _private_
- `float warpFrequency`

#### Methods / Constructors

- **method** `public CellNoiseField(int seed, double scaleX, double scaleY, double scaleZ, double jitter, int octaves, @Nonnull FastNoiseLite.CellularReturnType cellType, @Nonnull FastNoiseLite.DomainWarpType domainWarpType, double warpAmount, double warpScale)`
- **method** `public CellNoiseField(int seed, double scaleX, double scaleY, double scaleZ, double jitter, int octaves, @Nonnull FastNoiseLite.CellularReturnType cellType)`
- **ctor** `DomainWarp(point)`
- **ctor** `DomainWarp(point)`
- **ctor** `DomainWarp(point)`
- **method** `new FastNoiseLite()`
- **method** `new FastNoiseLite()`
- **ctor** `getNoise(point.x, point.y, point.z)`
- **ctor** `getNoise(x, y, z)`
- **ctor** `getNoise(point.x, point.y, point.z)`
- **ctor** `getNoise(x, y, z)`
- **ctor** `getNoise(point.x, point.y)`
- **ctor** `getNoise(x, z)`
- **ctor** `if(this.doDomainWarp)`
- **ctor** `if(this.doDomainWarp)`
- **ctor** `if(this.doDomainWarp)`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException()`
- **ctor** `setCellularDistanceFunction(FastNoiseLite.CellularDistanceFunction.Euclidean)`
- **ctor** `setCellularDistanceFunction(FastNoiseLite.CellularDistanceFunction.Euclidean)`
- **ctor** `setCellularReturnType(cellType)`
- **ctor** `setCellularReturnType(cellType)`
- **ctor** `setDomainWarpFreq(warpFrequency)`
- **ctor** `setDomainWarpType(FastNoiseLite.DomainWarpType.OpenSimplex2)`
- **ctor** `setFractalOctaves(octaves)`
- **ctor** `setFractalOctaves(octaves)`
- **ctor** `setFractalType(FastNoiseLite.FractalType.FBm)`
- **ctor** `setFractalType(FastNoiseLite.FractalType.FBm)`
- **ctor** `setFrequency(frequency)`
- **ctor** `setFrequency(frequency)`
- **ctor** `setNoiseType(FastNoiseLite.NoiseType.Cellular)`
- **ctor** `setNoiseType(FastNoiseLite.NoiseType.Cellular)`
- **ctor** `setSeed(seed)`
- **ctor** `setSeed(seed)`
- **method** `double valueAt(double x, double y, double z, double w)`  
  _public_
- **method** `double valueAt(double x, double y, double z)`  
  _public_
- **method** `double valueAt(double x, double z)`  
  _public_
- **method** `double valueAt(double x)`  
  _public_

