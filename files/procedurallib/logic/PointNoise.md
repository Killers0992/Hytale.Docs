# procedurallib/logic/PointNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/PointNoise.java`

## Types

### class `PointNoise`

```java
public class PointNoise implements NoiseFunction
```

#### Fields

- `double dist2`
- `double dist2`
- `double innerRadius2`  
  _final_
- `double invRange2`  
  _transient_
- `double outerRadius2`  
  _final_
- `double range`
- `double x`  
  _final_
- `double y`  
  _final_
- `double z`  
  _final_

#### Methods / Constructors

- **method** `double get(int seed, int seedOffset, double x, double y)`  
  _public_
- **method** `double get(int seed, int seedOffset, double x, double y, double z)`  
  _public_
- **ctor** `if(dist2 <= this.innerRadius2)`
- **ctor** `if(dist2 >= this.outerRadius2)`
- **ctor** `if(dist2 <= this.innerRadius2)`
- **ctor** `if(dist2 >= this.outerRadius2)`
- **ctor** `lengthSquared(x - this.x, y - this.y)`
- **ctor** `lengthSquared(x - this.x, y - this.y, this.z - z)`
- **method** `public PointNoise(double x, double y, double z, double innerRadius, double outerRadius)`

