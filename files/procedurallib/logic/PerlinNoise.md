# procedurallib/logic/PerlinNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/PerlinNoise.java`

## Types

### class `PerlinNoise`

```java
public class PerlinNoise implements NoiseFunction /* */
```

#### Fields

- `GeneralNoise.InterpolationFunction interpolationFunction`  
  _final_
- `int x0`
- `int x0`
- `int x1`
- `int x1`
- `double xd0`
- `double xd0`
- `double xd1`
- `double xd1`
- `double xf0`
- `double xf00`
- `double xf01`
- `double xf1`
- `double xf10`
- `double xf11`
- `double xs`
- `double xs`
- `int y0`
- `int y0`
- `int y1`
- `int y1`
- `double yd0`
- `double yd0`
- `double yd1`
- `double yd1`
- `double yf0`
- `double yf1`
- `double ys`
- `double ys`
- `int z0`
- `int z1`
- `double zd0`
- `double zd1`
- `double zs`

#### Methods / Constructors

- **ctor** `fastFloor(x)`
- **ctor** `fastFloor(y)`
- **ctor** `fastFloor(x)`
- **ctor** `fastFloor(y)`
- **ctor** `fastFloor(z)`
- **method** `double get(int seed, int offsetSeed, double x, double y)`  
  _public_
- **method** `double get(int seed, int offsetSeed, double x, double y, double z)`  
  _public_
- **method** `GeneralNoise.InterpolationFunction getInterpolationFunction()`  
  _public_
- **ctor** `interpolate(x - x0)`
- **ctor** `interpolate(y - y0)`
- **ctor** `interpolate(x - x0)`
- **ctor** `interpolate(y - y0)`
- **ctor** `interpolate(z - z0)`
- **ctor** `lerp(xf0, xf1, ys)`
- **ctor** `lerp(xf00, xf10, ys)`
- **ctor** `lerp(xf01, xf11, ys)`
- **ctor** `lerp(yf0, yf1, zs)`
- **method** `public PerlinNoise(GeneralNoise.InterpolationFunction interpolationFunction)`
- **method** `String toString()`  
  _public_

