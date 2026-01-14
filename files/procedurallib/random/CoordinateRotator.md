# procedurallib/random/CoordinateRotator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/random/CoordinateRotator.java`

## Types

### class `CoordinateRotator`

```java
public class CoordinateRotator implements ICoordinateRandomizer /* */
```

#### Fields

- `double[] matrix`  
  _final_
- `CoordinateRotator NONE`  
  _final_
- `double pitch`  
  _final_
- `double px1`
- `double py1`
- `double pz1`
- `double sinPitch`
- `double sinYaw`
- `int X0`  
  _final_
- `int X1`  
  _final_
- `int X2`  
  _final_
- `int Y0`  
  _final_
- `int Y1`  
  _final_
- `int Y2`  
  _final_
- `double yaw`  
  _final_
- `double yx1`
- `double yy1`
- `double yz1`
- `int Z0`  
  _final_
- `int Z1`  
  _final_
- `int Z2`  
  _final_

#### Methods / Constructors

- **method** `new CoordinateRotator(0.0D, 0.0D)`
- **method** `public CoordinateRotator(double pitch, double yaw)`
- **ctor** `cos(yaw)`
- **ctor** `cos(pitch)`
- **ctor** `createRotationMatrix(pitch, yaw)`
- **method** `double[] createRotationMatrix(double pitch, double yaw)`  
  _static_
- **method** `double dot(double x1, double y1, double z1, double x2, double y2, double z2)`  
  _static_
- **method** `double randomDoubleX(int seed, double x, double y)`  
  _public_
- **method** `double randomDoubleX(int seed, double x, double y, double z)`  
  _public_
- **method** `double randomDoubleY(int seed, double x, double y)`  
  _public_
- **method** `double randomDoubleY(int seed, double x, double y, double z)`  
  _public_
- **method** `double randomDoubleZ(int seed, double x, double y, double z)`  
  _public_
- **method** `double rotateX(double x, double y)`  
  _public_
- **method** `double rotateX(double x, double y, double z)`  
  _public_
- **method** `return rotateX(x, y)`
- **method** `return rotateX(x, y, z)`
- **method** `double rotateY(double x, double y)`  
  _public_
- **method** `double rotateY(double x, double y, double z)`  
  _public_
- **method** `return rotateY(x, y)`
- **method** `return rotateY(x, y, z)`
- **method** `double rotateZ(double x, double y, double z)`  
  _public_
- **method** `return rotateZ(x, y, z)`
- **method** `String toString()`  
  _public_

