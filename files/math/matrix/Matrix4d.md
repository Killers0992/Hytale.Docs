# math/matrix/Matrix4d.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/matrix/Matrix4d.java`

## Types

### class `Matrix4d`

```java
public class Matrix4d
```

#### Fields

- `double a00`
- `double a01`
- `double a02`
- `double a03`
- `double a10`
- `double a11`
- `double a12`
- `double a13`
- `double a20`
- `double a21`
- `double a22`
- `double a23`
- `double a30`
- `double a31`
- `double a32`
- `double a33`
- `double atmp0`
- `double atmp1`
- `double atmp10`
- `double atmp11`
- `double atmp2`
- `double atmp3`
- `double atmp4`
- `double atmp5`
- `double atmp6`
- `double atmp7`
- `double atmp8`
- `double atmp9`
- `double b00`
- `double b01`
- `double b02`
- `double b03`
- `double b10`
- `double b11`
- `double b12`
- `double b13`
- `double b20`
- `double b21`
- `double b22`
- `double b23`
- `double b30`
- `double b31`
- `double b32`
- `double b33`
- `double btmp0`
- `double btmp1`
- `double btmp10`
- `double btmp11`
- `double btmp2`
- `double btmp3`
- `double btmp4`
- `double btmp5`
- `double btmp6`
- `double btmp7`
- `double btmp8`
- `double btmp9`
- `int COLUMNS`  
  _final_
- `double cos`
- `double cx`
- `double cxsy`
- `double cy`
- `double cz`
- `float[] data`
- `return data`
- `double det`
- `double dirX`
- `double dirY`
- `double dirZ`
- `double dst0`
- `double dst1`
- `double dst10`
- `double dst11`
- `double dst12`
- `double dst13`
- `double dst14`
- `double dst15`
- `double dst2`
- `double dst3`
- `double dst4`
- `double dst5`
- `double dst6`
- `double dst7`
- `double dst8`
- `double dst9`
- `double f`
- `return false`
- `int FIELDS`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `double invdet`
- `double invW`
- `double[] m`  
  _final_
- `int M00`  
  _final_
- `int M01`  
  _final_
- `int M02`  
  _final_
- `int M03`  
  _final_
- `int M10`  
  _final_
- `int M11`  
  _final_
- `int M12`  
  _final_
- `int M13`  
  _final_
- `int M20`  
  _final_
- `int M21`  
  _final_
- `int M22`  
  _final_
- `int M23`  
  _final_
- `int M30`  
  _final_
- `int M31`  
  _final_
- `int M32`  
  _final_
- `int M33`  
  _final_
- `double r`
- `double r_depth`
- `double r_depth`
- `double r_height`
- `double r_height`
- `double r_width`
- `double r_width`
- `return result`
- `return result`
- `double rlf`
- `double rls`
- `int ROWS`  
  _final_
- `double sin`
- `double src0`
- `double src1`
- `double src10`
- `double src11`
- `double src12`
- `double src13`
- `double src14`
- `double src15`
- `double src2`
- `double src3`
- `double src4`
- `double src5`
- `double src6`
- `double src7`
- `double src8`
- `double src9`
- `double sx`
- `double sx`
- `double sxsy`
- `double sy`
- `double sy`
- `double sz`
- `double sz`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return true`
- `double ux`
- `double uy`
- `double uz`
- `return vec`
- `double w`
- `double w`
- `double x`
- `double x`
- `double x`
- `double x`
- `double y`
- `double y`
- `double y`
- `double y`
- `double z`
- `double z`
- `double z`
- `double z`

#### Methods / Constructors

- **method** `Matrix4d add(int idx, double val)`  
  _public_
- **method** `Matrix4d add(int col, int row, double val)`  
  _public_
- **ctor** `arraycopy(other.m, 0, this.m, 0, 16)`
- **method** `float[] asFloatData()`  
  _public_
- **ctor** `assign(other)`
- **method** `Matrix4d assign(@Nonnull Matrix4d other)`  
  _public_
- **method** `Matrix4d assign(double m00, double m10, double m20, double m30, double m01, double m11, double m21, double m31, double m02, double m12, double m22, double m32, double m03, double m13, double m23, double m33)`  
  _public_
- **ctor** `assign(x * invW, y * invW, z * invW)`
- **ctor** `assign(x, y, z)`
- **ctor** `assign(x, y, z, w)`
- **ctor** `cos(a)`
- **ctor** `cos(x)`
- **ctor** `cos(y)`
- **ctor** `cos(z)`
- **ctor** `fill(this.m, 0.0D)`
- **ctor** `for(int i = 0; i < 16;)`
- **ctor** `for(int i = 0; i < 4; i++)`
- **ctor** `for(int i = 0; i < 4; i++)`
- **ctor** `for(int i = 0; i < 16; i++)`
- **method** `double get(int idx)`  
  _public_
- **method** `double get(int col, int row)`  
  _public_
- **method** `double[] getData()`  
  _public_
- **method** `Matrix4d identity()`  
  _public_
- **method** `int idx(int col, int row)`  
  _static_
- **method** `boolean invert()`  
  _public_
- **ctor** `length(dirX, dirY, dirZ)`
- **ctor** `length(sx, sy, sz)`
- **method** `public Matrix4d()`
- **method** `public Matrix4d(@Nonnull Matrix4d other)`
- **method** `public Matrix4d(double[] m)`
- **method** `Vector4d multiply(@Nonnull Vector4d vec)`  
  _public_
- **method** `return multiply(vec, vec)`
- **method** `Vector4d multiply(@Nonnull Vector4d vec, @Nonnull Vector4d result)`  
  _public_
- **method** `Matrix4d multiply(@Nonnull Matrix4d other)`  
  _public_
- **method** `Vector3d multiplyDirection(@Nonnull Vector3d vec)`  
  _public_
- **method** `Vector3d multiplyPosition(@Nonnull Vector3d vec)`  
  _public_
- **method** `return multiplyPosition(vec, vec)`
- **method** `Vector3d multiplyPosition(@Nonnull Vector3d vec, @Nonnull Vector3d result)`  
  _public_
- **method** `Matrix4d projectionCone(double fov, double aspect, double near, double far)`  
  _public_
- **method** `Matrix4d projectionFrustum(double left, double right, double bottom, double top, double near, double far)`  
  _public_
- **method** `Matrix4d projectionOrtho(double left, double right, double bottom, double top, double near, double far)`  
  _public_
- **method** `Matrix4d rotateAxis(double a, double x, double y, double z, @Nonnull Matrix4d tmp)`  
  _public_
- **method** `Matrix4d rotateEuler(double x, double y, double z, @Nonnull Matrix4d tmp)`  
  _public_
- **method** `Matrix4d scale(double x, double y, double z)`  
  _public_
- **method** `Matrix4d set(int idx, double val)`  
  _public_
- **method** `Matrix4d set(int col, int row, double val)`  
  _public_
- **method** `Matrix4d setRotateAxis(double a, double x, double y, double z)`  
  _public_
- **method** `Matrix4d setRotateEuler(double x, double y, double z)`  
  _public_
- **ctor** `sin(a)`
- **ctor** `sin(x)`
- **ctor** `sin(y)`
- **ctor** `sin(z)`
- **ctor** `tan(fov * 0.5D)`
- **ctor** `this(new double[16])`
- **ctor** `this()`
- **method** `String toString()`  
  _public_
- **method** `Matrix4d translate(@Nonnull Vector3d vec)`  
  _public_
- **method** `return translate(vec.x, vec.y, vec.z)`
- **method** `Matrix4d translate(double x, double y, double z)`  
  _public_
- **ctor** `translate(-eyeX, -eyeY, -eyeZ)`
- **method** `return viewDirection(eyeX, eyeY, eyeZ, dirX, dirY, dirZ, upX, upY, upZ)`
- **method** `Matrix4d viewDirection(double eyeX, double eyeY, double eyeZ, double dirX, double dirY, double dirZ, double upX, double upY, double upZ)`  
  _public_
- **method** `Matrix4d viewTarget(double eyeX, double eyeY, double eyeZ, double centerX, double centerY, double centerZ, double upX, double upY, double upZ)`  
  _public_

