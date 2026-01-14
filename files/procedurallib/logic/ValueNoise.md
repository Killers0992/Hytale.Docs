# procedurallib/logic/ValueNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/ValueNoise.java`

## Types

### class `ValueNoise`

```java
public class ValueNoise implements NoiseFunction /* */
```

#### Fields

- `GeneralNoise.InterpolationFunction interpolationFunction`  
  _final_
- `int x0`
- `int x0`
- `int x1`
- `int x1`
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
- `double yf0`
- `double yf1`
- `double ys`
- `double ys`
- `int z0`
- `int z1`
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
- **ctor** `lerp(xf00, xf10, ys)`
- **ctor** `lerp(xf01, xf11, ys)`
- **method** `String toString()`  
  _public_
- **method** `public ValueNoise(GeneralNoise.InterpolationFunction interpolationFunction)`

