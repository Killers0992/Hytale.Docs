# procedurallib/logic/GridNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/GridNoise.java`

## Types

### class `GridNoise`

```java
public class GridNoise implements NoiseFunction
```

#### Fields

- `double d`
- `double d`
- `double t`
- `double t`
- `double t`
- `double t`
- `double t`
- `double t`
- `double thicknessX`  
  _final_
- `double thicknessX_m1`  
  _final_
- `double thicknessY`  
  _final_
- `double thicknessY_m1`  
  _final_
- `double thicknessZ`  
  _final_
- `double thicknessZ_m1`  
  _final_

#### Methods / Constructors

- **ctor** `floor(x)`
- **ctor** `floor(y)`
- **ctor** `floor(x)`
- **ctor** `floor(y)`
- **ctor** `floor(z)`
- **method** `double get(int seed, int offsetSeed, double x, double y)`  
  _public_
- **method** `double get(int seed, int offsetSeed, double x, double y, double z)`  
  _public_
- **method** `public GridNoise(double thicknessX, double thicknessY, double thicknessZ)`
- **ctor** `if(x < this.thicknessX)`
- **method** `else if(x > this.thicknessX_m1)`
- **ctor** `if(y < this.thicknessY)`
- **method** `else if(y > this.thicknessY_m1)`
- **ctor** `if(x < this.thicknessX)`
- **method** `else if(x > this.thicknessX_m1)`
- **ctor** `if(y < this.thicknessY)`
- **method** `else if(y > this.thicknessY_m1)`
- **ctor** `if(z < this.thicknessZ)`
- **method** `else if(z > this.thicknessZ_m1)`
- **method** `String toString()`  
  _public_

