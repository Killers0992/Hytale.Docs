# server/npc/util/AimingHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/AimingHelper.java`

## Types

### class `AimingHelper`

```java
public class AimingHelper
```

#### Fields

- `double c`
- `double c`
- `double cx`
- `double cy`
- `double d1`
- `double d1`
- `return false`
- `return false`
- `return false`
- `return false`
- `double k`
- `int MIN_GRAVITY_FOR_PARABOLA`  
  _final_
- `double minThrowSpeed`
- `double peak`
- `float pitch`
- `double t`
- `return throwSpeed`
- `return true`
- `return true`
- `return true`
- `return true`
- `double x2`

#### Methods / Constructors

- **ctor** `atan2(height, distance)`
- **ctor** `atan2(height, distance)`
- **method** `boolean computePitch(double distance, double height, double velocity, double gravity, @Nonnull float[] resultingPitch)`  
  _static_
- **method** `double ensurePossibleThrowSpeed(double distance, double y, double gravity, double throwSpeed)`  
  _static_
- **ctor** `if(x2 < 1.0000000000000002E-10D)`
- **ctor** `if(distance * distance < 1.0000000000000002E-10D)`
- **ctor** `if(d1 <= 0.0D)`
- **ctor** `if(height > 0.0D)`
- **ctor** `if(gravity < 3.0D)`
- **ctor** `if(k < 0.0D)`
- **method** `new IllegalArgumentException("computePitch requires a result array of size 2 for storing the resulting pitch")`
- **ctor** `max(d1, throwSpeed)`
- **ctor** `max(minThrowSpeed, throwSpeed)`
- **ctor** `sqrt(2.0D * t)`
- **ctor** `sqrt(gravity / c)`
- **ctor** `sqrt(k)`

