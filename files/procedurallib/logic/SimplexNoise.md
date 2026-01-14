# procedurallib/logic/SimplexNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/SimplexNoise.java`

## Types

### class `SimplexNoise`

```java
public class SimplexNoise implements NoiseFunction /* */
```

#### Fields

- `double F2`  
  _final_
- `double F3`  
  _final_
- `double G2`  
  _final_
- `double G3`  
  _final_
- `double G33`  
  _final_
- `int i`
- `int i`
- `SimplexNoise INSTANCE`  
  _final_
- `int j`
- `int j`
- `int k`
- `double P1_F2`  
  _final_
- `double x0`
- `double x0`
- `double X0`
- `double x1`
- `double x1`
- `double x2`
- `double x2`
- `double x3`
- `double y0`
- `double y0`
- `double Y0`
- `double y1`
- `double y1`
- `double y2`
- `double y2`
- `double y3`
- `double z0`
- `double z1`
- `double z2`
- `double z3`

#### Methods / Constructors

- **ctor** `fastFloor(x + t)`
- **ctor** `fastFloor(y + t)`
- **ctor** `fastFloor(x + t)`
- **ctor** `fastFloor(y + t)`
- **ctor** `fastFloor(z + t)`
- **method** `double get(int seed, int offsetSeed, double x, double y)`  
  _public_
- **method** `double get(int seed, int offsetSeed, double x, double y, double z)`  
  _public_
- **ctor** `gradCoord2D(offsetSeed, i, j, x0, y0)`
- **ctor** `gradCoord2D(offsetSeed, i + i1, j + j1, x1, y1)`
- **ctor** `gradCoord2D(offsetSeed, i + 1, j + 1, x2, y2)`
- **ctor** `gradCoord3D(offsetSeed, i, j, k, x0, y0, z0)`
- **ctor** `gradCoord3D(offsetSeed, i + i1, j + j1, k + k1, x1, y1, z1)`
- **ctor** `gradCoord3D(offsetSeed, i + i2, j + j2, k + k2, x2, y2, z2)`
- **ctor** `gradCoord3D(offsetSeed, i + 1, j + 1, k + 1, x3, y3, z3)`
- **ctor** `if(x0 > y0)`
- **ctor** `if(t < 0.0D)`
- **ctor** `if(t < 0.0D)`
- **ctor** `if(t < 0.0D)`
- **ctor** `if(x0 >= y0)`
- **ctor** `if(y0 >= z0)`
- **method** `else if(x0 >= z0)`
- **method** `else if(y0 < z0)`
- **method** `else if(x0 < z0)`
- **ctor** `if(t < 0.0D)`
- **ctor** `if(t < 0.0D)`
- **ctor** `if(t < 0.0D)`
- **ctor** `if(t < 0.0D)`
- **method** `new SimplexNoise()`
- **method** `String toString()`  
  _public_

