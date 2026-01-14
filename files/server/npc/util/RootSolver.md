# server/npc/util/RootSolver.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/RootSolver.java`

## Types

### class `RootSolver`

```java
public class RootSolver
```

#### Fields

- `double A`
- `double A`
- `double B`
- `double B`
- `double C`
- `double C`
- `double cb_p`
- `double coeff0`
- `double coeff0`
- `double coeff1`
- `double coeff1`
- `double coeff2`
- `double coeff2`
- `double coeff3`
- `double coeff3`
- `double D`
- `double D`
- `double D`
- `double EQN_EPS`  
  _final_
- `int i`
- `int i`
- `double M_PI`  
  _final_
- `int num`
- `< num`
- `return num`
- `int num`
- `< num`
- `return num`
- `double p`
- `double p`
- `double p`
- `double phi`
- `double q`
- `double q`
- `double q`
- `double r`
- `double sq_A`
- `double sq_A`
- `double sqrt_D`
- `double sqrt_D`
- `double sub`
- `double sub`
- `double t`
- `double u`
- `double u`
- `double u`
- `double v`
- `double v`
- `double z`

#### Methods / Constructors

- **ctor** `cos(phi)`
- **ctor** `cos(phi + 1.0471975511965976D)`
- **ctor** `cos(phi - 1.0471975511965976D)`
- **method** `double cubicRoot(double x)`  
  _static_
- **ctor** `cubicRoot(-q)`
- **ctor** `cubicRoot(sqrt_D - q)`
- **ctor** `cubicRoot(sqrt_D + q)`
- **ctor** `for(int i = 0; i < num; i++)`
- **ctor** `for(int i = 0; i < num; i++)`
- **ctor** `if(D < 0.0D)`
- **method** `else if(D < 0.0D)`
- **method** `else if(u > 0.0D)`
- **method** `else if(v > 0.0D)`
- **method** `boolean isZero(double x)`  
  _static_
- **ctor** `return(x > -1.0E-15D && x < 1.0E-15D)`
- **method** `int solveCubic(double c3, double c2, double c1, double c0, double[] results)`  
  _static_
- **ctor** `solveCubic(coeff3, coeff2, coeff1, coeff0, results)`
- **ctor** `solveCubic(coeff3, coeff2, coeff1, coeff0, results)`
- **method** `int solveQuadric(double c2, double c1, double c0, double[] results, int resultIndex)`  
  _static_
- **ctor** `solveQuadric(coeff2, coeff1, coeff0, results, 0)`
- **ctor** `solveQuadric(coeff2, coeff1, coeff0, results, num)`
- **method** `int solveQuartic(double c4, double c3, double c2, double c1, double c0, double[] results)`  
  _static_
- **ctor** `sqrt(D)`
- **ctor** `sqrt(-p)`
- **ctor** `sqrt(D)`
- **ctor** `sqrt(u)`
- **ctor** `sqrt(v)`

