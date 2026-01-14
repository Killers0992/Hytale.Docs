# math/util/MathUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/util/MathUtil.java`

## Types

### class `MathUtil`

```java
public class MathUtil
```

#### Fields

- `float alpha`
- `return angle`
- `double diff`
- `float distance`
- `double dx0`
- `double dx0`
- `double dx1`
- `double dx1`
- `double dy0`
- `double dy0`
- `double dy1`
- `double dy1`
- `double EPSILON_DOUBLE`  
  _final_
- `float EPSILON_FLOAT`  
  _final_
- `int exp`
- `int fbits`
- `int i`
- `return i`
- `int i`
- `return i`
- `int i`
- `return i`
- `long i`
- `return i`
- `int i`
- `return i`
- `long i`
- `return i`
- `int i`
- `return i`
- `int i`
- `return i`
- `return left`
- `int mant`
- `int mask`
- `double n`
- `double part`
- `float PITCH_EDGE_PADDING`  
  _static_
- `double position`
- `double pow`
- `double px`
- `double px`
- `double py`
- `double py`
- `float radAngle`
- `float radAngle`
- `int sign`
- `return sign`
- `double t`
- `double t`
- `return v`
- `return v`
- `return v`
- `return v`
- `return v`
- `return v`
- `return v`
- `int val`

#### Methods / Constructors

- **method** `int abs(int i)`  
  _static_
- **method** `int byteCount(int i)`  
  _static_
- **method** `int ceil(double d)`  
  _static_
- **method** `double clamp(double v, double min, double max)`  
  _static_
- **method** `float clamp(float v, float min, float max)`  
  _static_
- **method** `int clamp(int v, int min, int max)`  
  _static_
- **method** `long clamp(long v, long min, long max)`  
  _static_
- **method** `double clipToZero(double v)`  
  _static_
- **method** `return clipToZero(v, EPSILON_DOUBLE)`
- **method** `double clipToZero(double v, double epsilon)`  
  _static_
- **method** `float clipToZero(float v)`  
  _static_
- **method** `return clipToZero(v, EPSILON_FLOAT)`
- **method** `float clipToZero(float v, float epsilon)`  
  _static_
- **method** `boolean closeToZero(double v)`  
  _static_
- **method** `return closeToZero(v, EPSILON_DOUBLE)`
- **method** `boolean closeToZero(double v, double epsilon)`  
  _static_
- **method** `boolean closeToZero(float v)`  
  _static_
- **method** `return closeToZero(v, EPSILON_FLOAT)`
- **method** `boolean closeToZero(float v, float epsilon)`  
  _static_
- **method** `double compareAngle(double a, double b)`  
  _static_
- **ctor** `cos(radAngle)`
- **ctor** `cos(radAngle)`
- **method** `double distanceToInfLineSq(double x, double y, double ax, double ay, double bx, double by)`  
  _static_
- **method** `return distanceToInfLineSq(x, y, ax, ay, dx0, dy0, dx1, dy1)`
- **method** `double distanceToInfLineSq(double x, double y, double ax, double ay, double dxAx, double dyAy, double dBxAx, double dByAy)`  
  _static_
- **method** `double distanceToLineSq(double x, double y, double ax, double ay, double bx, double by)`  
  _static_
- **method** `return distanceToLineSq(x, y, ax, ay, bx, by, dx0, dy0, dx1, dy1)`
- **method** `double distanceToLineSq(double x, double y, double ax, double ay, double bx, double by, double dxAx, double dyAy, double dBxAx, double dByAy)`  
  _static_
- **method** `int fastCeil(float f)`  
  _static_
- **method** `long fastCeil(double d)`  
  _static_
- **method** `return fastFloor(f + 0.5F)`
- **method** `return fastFloor(d + 0.5D)`
- **method** `int fastFloor(float f)`  
  _static_
- **method** `long fastFloor(double d)`  
  _static_
- **method** `int fastRound(float f)`  
  _static_
- **method** `long fastRound(double d)`  
  _static_
- **ctor** `floatToIntBits(fval)`
- **method** `int floor(double d)`  
  _static_
- **ctor** `floor(n)`
- **method** `double floorMod(double x, double y)`  
  _static_
- **method** `String getNameForHitNormal(Vector3f normal)`  
  _static_
- **method** `int getPercentageOf(int index, int max)`  
  _static_
- **method** `Vector3f getRotationForHitNormal(Vector3f normal)`  
  _static_
- **method** `int halfFloatFromFloat(float fval)`  
  _static_
- **method** `float halfFloatToFloat(int hbits)`  
  _static_
- **ctor** `if(d > 0.0D && d != i)`
- **ctor** `if(f > 0.0F && f != i)`
- **ctor** `if(d > 0.0D && d != i)`
- **ctor** `if(exp == 31744)`
- **method** `else if(exp != 0)`
- **method** `else if(mant != 0)`
- **ctor** `if(val >= 1199570944)`
- **ctor** `if(clockwise)`
- **ctor** `if(clockwise)`
- **ctor** `if(angle <= -3.1415927F)`
- **method** `else if(angle > 3.1415927F)`
- **ctor** `if(position >= 1.0D)`
- **ctor** `if(t > 1.0D)`
- **method** `else if(t > 0.0D)`
- **method** `double length(double x, double y)`  
  _static_
- **method** `double length(double x, double y, double z)`  
  _static_
- **method** `double lengthSquared(double x, double y)`  
  _static_
- **method** `double lengthSquared(double x, double y, double z)`  
  _static_
- **method** `float lerp(float a, float b, float t)`  
  _static_
- **method** `double lerp(double a, double b, double t)`  
  _static_
- **method** `float lerpAngle(float a, float b, float t)`  
  _static_
- **method** `float lerpUnclamped(float a, float b, float t)`  
  _static_
- **method** `double lerpUnclamped(double a, double b, double t)`  
  _static_
- **method** `float mapToRange(float value, float valueMin, float valueMax, float rangeMin, float rangeMax)`  
  _static_
- **method** `double maxValue(double v, double a, double b, double c)`  
  _static_
- **method** `double maxValue(double v, double a, double b)`  
  _static_
- **method** `byte maxValue(byte v, byte a, byte b)`  
  _static_
- **method** `byte maxValue(byte v, byte a, byte b, byte c)`  
  _static_
- **method** `int maxValue(int v, int a, int b)`  
  _static_
- **method** `double maxValue(double v, double a)`  
  _static_
- **method** `double minValue(double v, double a, double c)`  
  _static_
- **method** `int minValue(int v, int a, int c)`  
  _static_
- **ctor** `nextInt(min, max)`
- **method** `int packInt(int x, int z)`  
  _static_
- **method** `long packLong(int left, int right)`  
  _static_
- **method** `double percent(int v, int total)`  
  _static_
- **method** `double percentile(@Nonnull long[] sortedData, double percentile)`  
  _static_
- **ctor** `pow(10.0D, p)`
- **method** `double randomDouble(double min, double max)`  
  _static_
- **method** `float randomFloat(float min, float max)`  
  _static_
- **method** `int randomInt(int min, int max)`  
  _static_
- **ctor** `return(val >= min && val <= max)`
- **ctor** `return(v >= -epsilon && v <= epsilon)`
- **ctor** `return(v >= -epsilon && v <= epsilon)`
- **method** `Vector3i rotateVectorYAxis(@Nonnull Vector3i vector, int angle, boolean clockwise)`  
  _static_
- **method** `Vector3d rotateVectorYAxis(@Nonnull Vector3d vector, int angle, boolean clockwise)`  
  _static_
- **method** `double round(double d, int p)`  
  _static_
- **method** `float shortAngleDistance(float a, float b)`  
  _static_
- **method** `int sideOfLine(double x, double y, double ax, double ay, double bx, double by)`  
  _static_
- **ctor** `sin(radAngle)`
- **ctor** `sin(radAngle)`
- **ctor** `ulp(1.0D)`
- **ctor** `ulp(1.0F)`
- **method** `int unpackLeft(int packed)`  
  _static_
- **method** `int unpackLeft(long packed)`  
  _static_
- **method** `int unpackRight(int packed)`  
  _static_
- **method** `int unpackRight(long packed)`  
  _static_
- **method** `new Vector3d(x1, vector.y, z1)`
- **method** `new Vector3f(0.0F, 0.0F, 3.1415927F)`
- **method** `new Vector3f(0.0F, 0.0F, -1.5707964F)`
- **method** `new Vector3f(0.0F, 0.0F, 1.5707964F)`
- **method** `new Vector3f(1.5707964F, 0.0F, 0.0F)`
- **method** `new Vector3f(-1.5707964F, 0.0F, 0.0F)`
- **method** `new Vector3i(x1, vector.y, z1)`
- **ctor** `while(true)`
- **method** `boolean within(double val, double min, double max)`  
  _static_
- **method** `float wrapAngle(float angle)`  
  _static_

