# builtin/hytalegenerator/fields/noise/Simplex.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/fields/noise/Simplex.java`

## Types

### class `Simplex`

```java
class Simplex
```

#### Fields

- `double F2`  
  _final_
- `double F3`  
  _final_
- `double F4`  
  _final_
- `double G2`  
  _final_
- `double G3`  
  _final_
- `double G4`  
  _final_
- `int gi0`
- `int gi0`
- `int gi0`
- `int gi1`
- `int gi1`
- `int gi1`
- `int gi2`
- `int gi2`
- `int gi2`
- `int gi3`
- `int gi3`
- `int gi4`
- `Grad[] grad3`  
  _final_
- `Grad[] grad4`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i1`
- `int i2`
- `int i3`
- `int ii`
- `int ii`
- `int ii`
- `int j`
- `int j`
- `int j`
- `int j1`
- `int j2`
- `int j3`
- `int jj`
- `int jj`
- `int jj`
- `int k`
- `int k`
- `int k1`
- `int k2`
- `int k3`
- `int kk`
- `int kk`
- `int l`
- `int l1`
- `int l2`
- `int l3`
- `int ll`
- `short[] p`  
  _final_
- `short[] perm`  
  _final_
- `short[] permMod12`  
  _final_
- `int rankw`
- `int rankx`
- `int ranky`
- `int rankz`
- `double s`
- `double s`
- `double t`
- `double t`
- `double t`
- `double t0`
- `double t0`
- `double t0`
- `double t1`
- `double t1`
- `double t1`
- `double t2`
- `double t2`
- `double t2`
- `double t3`
- `double t3`
- `double t4`
- `double w`
- `double w0`
- `double W0`
- `double w1`
- `double w2`
- `double w3`
- `double w4`
- `double x`
- `double x0`
- `double x0`
- `double x0`
- `double X0`
- `double X0`
- `double X0`
- `double x1`
- `double x1`
- `double x1`
- `double x2`
- `double x2`
- `double x2`
- `double x3`
- `double x3`
- `double x4`
- `int xi`
- `double y`
- `double y0`
- `double y0`
- `double y0`
- `double Y0`
- `double Y0`
- `double Y0`
- `double y1`
- `double y1`
- `double y1`
- `double y2`
- `double y2`
- `double y2`
- `double y3`
- `double y3`
- `double y4`
- `double z`
- `double z0`
- `double z0`
- `double Z0`
- `double Z0`
- `double z1`
- `double z1`
- `double z2`
- `double z2`
- `double z3`
- `double z3`
- `double z4`

#### Methods / Constructors

- **method** `double dot(@Nonnull Grad g, double x, double y)`  
  _static_
- **method** `double dot(@Nonnull Grad g, double x, double y, double z)`  
  _static_
- **method** `double dot(@Nonnull Grad g, double x, double y, double z, double w)`  
  _static_
- **ctor** `dot(grad3[gi0], x0, y0)`
- **ctor** `dot(grad3[gi1], x1, y1)`
- **ctor** `dot(grad3[gi2], x2, y2)`
- **ctor** `dot(grad3[gi0], x0, y0, z0)`
- **ctor** `dot(grad3[gi1], x1, y1, z1)`
- **ctor** `dot(grad3[gi2], x2, y2, z2)`
- **ctor** `dot(grad3[gi3], x3, y3, z3)`
- **ctor** `dot(grad4[gi0], x0, y0, z0, w0)`
- **ctor** `dot(grad4[gi1], x1, y1, z1, w1)`
- **ctor** `dot(grad4[gi2], x2, y2, z2, w2)`
- **ctor** `dot(grad4[gi3], x3, y3, z3, w3)`
- **ctor** `dot(grad4[gi4], x4, y4, z4, w4)`
- **method** `int fastfloor(double x)`  
  _static_
- **ctor** `fastfloor(xin + s)`
- **ctor** `fastfloor(yin + s)`
- **ctor** `fastfloor(xin + s)`
- **ctor** `fastfloor(yin + s)`
- **ctor** `fastfloor(zin + s)`
- **ctor** `fastfloor(x + s)`
- **ctor** `fastfloor(y + s)`
- **ctor** `fastfloor(z + s)`
- **ctor** `fastfloor(w + s)`
- **ctor** `for(int i = 0; i < 512; i++)`
- **ctor** `Grad(double x, double y, double z)`
- **ctor** `Grad(double x, double y, double z, double w)`
- **ctor** `if(x0 > y0)`
- **ctor** `if(t0 < 0.0D)`
- **ctor** `if(t1 < 0.0D)`
- **ctor** `if(t2 < 0.0D)`
- **ctor** `if(x0 >= y0)`
- **ctor** `if(y0 >= z0)`
- **method** `else if(x0 >= z0)`
- **method** `else if(y0 < z0)`
- **method** `else if(x0 < z0)`
- **ctor** `if(t0 < 0.0D)`
- **ctor** `if(t1 < 0.0D)`
- **ctor** `if(t2 < 0.0D)`
- **ctor** `if(t3 < 0.0D)`
- **ctor** `if(x0 > y0)`
- **ctor** `if(x0 > z0)`
- **ctor** `if(x0 > w0)`
- **ctor** `if(y0 > z0)`
- **ctor** `if(y0 > w0)`
- **ctor** `if(z0 > w0)`
- **ctor** `if(t0 < 0.0D)`
- **ctor** `if(t1 < 0.0D)`
- **ctor** `if(t2 < 0.0D)`
- **ctor** `if(t3 < 0.0D)`
- **ctor** `if(t4 < 0.0D)`
- **method** `double noise(double xin, double yin)`  
  _static_
- **method** `double noise(double xin, double yin, double zin)`  
  _static_
- **method** `double noise(double x, double y, double z, double w)`  
  _static_

### class `Grad`

```java
static class Grad
```

#### Fields

- `double w`
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `Grad(double x, double y, double z)`
- **ctor** `Grad(double x, double y, double z, double w)`

