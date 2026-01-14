# procedurallib/logic/OldSimplexNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/OldSimplexNoise.java`

## Types

### class `OldSimplexNoise`

```java
public class OldSimplexNoise implements NoiseFunction /* */
```

#### Fields

- `byte aPoint`
- `byte aPoint`
- `double aScore`
- `double aScore`
- `double aScore`
- `double attn_ext`
- `double attn_ext0`
- `double attn_ext1`
- `double attn0`
- `double attn0`
- `double attn0`
- `double attn1`
- `double attn1`
- `double attn1`
- `double attn1`
- `double attn2`
- `double attn2`
- `double attn2`
- `double attn2`
- `double attn3`
- `double attn3`
- `double attn3`
- `double attn4`
- `double attn5`
- `double attn6`
- `byte bPoint`
- `byte bPoint`
- `double bScore`
- `double bScore`
- `double bScore`
- `byte c`
- `byte c`
- `byte c`
- `byte c`
- `byte c`
- `byte c`
- `double dx0`
- `double dx0`
- `double dx1`
- `double dx1`
- `double dx1`
- `double dx1`
- `double dx2`
- `double dx2`
- `double dx2`
- `double dx2`
- `double dx3`
- `double dx3`
- `double dx3`
- `double dx4`
- `double dx5`
- `double dx6`
- `double dy0`
- `double dy0`
- `double dy1`
- `double dy1`
- `double dy1`
- `double dy1`
- `double dy2`
- `double dy2`
- `double dy2`
- `double dy2`
- `double dy3`
- `double dy3`
- `double dy3`
- `double dy4`
- `double dy5`
- `double dy6`
- `double dz0`
- `double dz1`
- `double dz1`
- `double dz1`
- `double dz2`
- `double dz2`
- `double dz2`
- `double dz3`
- `double dz3`
- `double dz3`
- `double dz4`
- `double dz5`
- `double dz6`
- `DoubleArray.Double2 g`
- `DoubleArray.Double3 g`
- `DoubleArray.Double2[] gradients2D`  
  _static_
- `DoubleArray.Double3[] gradients3D`  
  _static_
- `int hash`
- `int hash`
- `OldSimplexNoise INSTANCE`  
  _final_
- `double inSum`
- `double inSum`
- `double NORM_CONSTANT_2D`  
  _final_
- `double NORM_CONSTANT_3D`  
  _final_
- `double p1`
- `double p2`
- `double p3`
- `double score`
- `double score`
- `double SQUISH_CONSTANT_2D`  
  _final_
- `double SQUISH_CONSTANT_3D`  
  _final_
- `double squishOffset`
- `double squishOffset`
- `double STRETCH_CONSTANT_2D`  
  _final_
- `double STRETCH_CONSTANT_3D`  
  _final_
- `double stretchOffset`
- `double stretchOffset`
- `double value`
- `double value`
- `double wins`
- `double wins`
- `double xb`
- `double xb`
- `int xi`
- `double xins`
- `double xins`
- `double xs`
- `double xs`
- `int xsb`
- `int xsb`
- `double yb`
- `double yb`
- `double yins`
- `double yins`
- `double ys`
- `double ys`
- `int ysb`
- `int ysb`
- `double zb`
- `double zins`
- `double zins`
- `double zins`
- `double zs`
- `int zsb`

#### Methods / Constructors

- **ctor** `extrapolate(offsetSeed, xsb + 1, ysb + 0, dx1, dy1)`
- **ctor** `extrapolate(offsetSeed, xsb + 0, ysb + 1, dx2, dy2)`
- **ctor** `extrapolate(offsetSeed, xsb, ysb, dx0, dy0)`
- **ctor** `extrapolate(offsetSeed, xsv_ext, ysv_ext, dx_ext, dy_ext)`
- **ctor** `extrapolate(offsetSeed, xsb + 0, ysb + 0, zsb + 0, dx0, dy0, dz0)`
- **ctor** `extrapolate(offsetSeed, xsb + 1, ysb + 0, zsb + 0, dx1, dy1, dz1)`
- **ctor** `extrapolate(offsetSeed, xsb + 0, ysb + 1, zsb + 0, dx2, dy2, dz2)`
- **ctor** `extrapolate(offsetSeed, xsb + 0, ysb + 0, zsb + 1, dx3, dy3, dz3)`
- **ctor** `extrapolate(offsetSeed, xsb + 1, ysb + 1, zsb + 0, dx3, dy3, dz3)`
- **ctor** `extrapolate(offsetSeed, xsb + 1, ysb + 0, zsb + 1, dx2, dy2, dz2)`
- **ctor** `extrapolate(offsetSeed, xsb + 0, ysb + 1, zsb + 1, dx1, dy1, dz1)`
- **ctor** `extrapolate(offsetSeed, xsb + 1, ysb + 1, zsb + 1, dx0, dy0, dz0)`
- **ctor** `extrapolate(offsetSeed, xsb + 1, ysb + 0, zsb + 0, dx1, dy1, dz1)`
- **ctor** `extrapolate(offsetSeed, xsb + 0, ysb + 1, zsb + 0, dx2, dy2, dz2)`
- **ctor** `extrapolate(offsetSeed, xsb + 0, ysb + 0, zsb + 1, dx3, dy3, dz3)`
- **ctor** `extrapolate(offsetSeed, xsb + 1, ysb + 1, zsb + 0, dx4, dy4, dz4)`
- **ctor** `extrapolate(offsetSeed, xsb + 1, ysb + 0, zsb + 1, dx5, dy5, dz5)`
- **ctor** `extrapolate(offsetSeed, xsb + 0, ysb + 1, zsb + 1, dx6, dy6, dz6)`
- **ctor** `extrapolate(offsetSeed, xsv_ext0, ysv_ext0, zsv_ext0, dx_ext0, dy_ext0, dz_ext0)`
- **ctor** `extrapolate(offsetSeed, xsv_ext1, ysv_ext1, zsv_ext1, dx_ext1, dy_ext1, dz_ext1)`
- **method** `double extrapolate(int seed, int x, int y, double xd, double yd)`  
  _static_
- **method** `double extrapolate(int seed, int x, int y, int z, double xd, double yd, double zd)`  
  _static_
- **ctor** `fastFloor(xs)`
- **ctor** `fastFloor(ys)`
- **ctor** `fastFloor(xs)`
- **ctor** `fastFloor(ys)`
- **ctor** `fastFloor(zs)`
- **method** `int fastFloor(double x)`  
  _static_
- **method** `double get(int seed, int offsetSeed, double x, double y)`  
  _public_
- **method** `double get(int seed, int offsetSeed, double x, double y, double z)`  
  _public_
- **ctor** `if(attn1 > 0.0D)`
- **ctor** `if(attn2 > 0.0D)`
- **ctor** `if(inSum <= 1.0D)`
- **ctor** `if(zins > xins || zins > yins)`
- **ctor** `if(xins > yins)`
- **ctor** `if(zins < xins || zins < yins)`
- **ctor** `if(xins > yins)`
- **ctor** `if(attn0 > 0.0D)`
- **ctor** `if(attn_ext > 0.0D)`
- **ctor** `if(inSum <= 1.0D)`
- **ctor** `if(aScore >= bScore && zins > bScore)`
- **method** `else if(aScore < bScore && zins > aScore)`
- **ctor** `if(wins > aScore || wins > bScore)`
- **ctor** `if(attn0 > 0.0D)`
- **ctor** `if(attn1 > 0.0D)`
- **ctor** `if(attn2 > 0.0D)`
- **ctor** `if(attn3 > 0.0D)`
- **method** `else if(inSum >= 2.0D)`
- **ctor** `if(aScore <= bScore && zins < bScore)`
- **method** `else if(aScore > bScore && zins < aScore)`
- **ctor** `if(wins < aScore || wins < bScore)`
- **ctor** `if(attn3 > 0.0D)`
- **ctor** `if(attn2 > 0.0D)`
- **ctor** `if(attn1 > 0.0D)`
- **ctor** `if(attn0 > 0.0D)`
- **ctor** `if(p1 > 1.0D)`
- **ctor** `if(p2 > 1.0D)`
- **ctor** `if(p3 > 1.0D)`
- **ctor** `if(aScore <= bScore && aScore < score)`
- **method** `else if(aScore > bScore && bScore < score)`
- **ctor** `if(aScore <= bScore && aScore < score)`
- **method** `else if(aScore > bScore && bScore < score)`
- **ctor** `if(bool2 == bool4)`
- **ctor** `if(bool2)`
- **ctor** `if(bool2)`
- **ctor** `if(attn1 > 0.0D)`
- **ctor** `if(attn2 > 0.0D)`
- **ctor** `if(attn3 > 0.0D)`
- **ctor** `if(attn4 > 0.0D)`
- **ctor** `if(attn5 > 0.0D)`
- **ctor** `if(attn6 > 0.0D)`
- **ctor** `if(attn_ext0 > 0.0D)`
- **ctor** `if(attn_ext1 > 0.0D)`
- **method** `new OldSimplexNoise()`
- **method** `String toString()`  
  _public_

