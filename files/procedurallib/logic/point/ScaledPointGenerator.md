# procedurallib/logic/point/ScaledPointGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/point/ScaledPointGenerator.java`

## Types

### class `ScaledPointGenerator`

```java
public class ScaledPointGenerator implements IPointGenerator /* */
```

#### Fields

- `ResultBuffer.ResultBuffer2d buf`
- `return buf`
- `ResultBuffer.ResultBuffer3d buf`
- `return buf`
- `ResultBuffer.ResultBuffer2d buf`
- `return buf`
- `ResultBuffer.ResultBuffer3d buf`
- `return buf`
- `return false`
- `return false`
- `PointGenerator pointGenerator`  
  _final_
- `int result`
- `return result`
- `double scale`  
  _final_
- `long temp`
- `ScaledPointGenerator that`
- `return true`

#### Methods / Constructors

- **method** `void collect(int seed, double minX, double minY, double maxX, double maxY, IPointGenerator.PointConsumer2d consumer)`  
  _public_
- **ctor** `doubleToLongBits(this.scale)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(that.pointGenerator)`
- **method** `double getInterval()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **method** `ResultBuffer.ResultBuffer2d nearest2D(int seed, double x, double y)`  
  _public_
- **ctor** `nearest2D(seed, x * this.scale, y * this.scale)`
- **method** `ResultBuffer.ResultBuffer3d nearest3D(int seed, double x, double y, double z)`  
  _public_
- **ctor** `nearest3D(seed, x * this.scale, y * this.scale, z * this.scale)`
- **method** `public ScaledPointGenerator(PointGenerator pointGenerator, double scale)`
- **method** `String toString()`  
  _public_
- **method** `ResultBuffer.ResultBuffer2d transition2D(int seed, double x, double y)`  
  _public_
- **ctor** `transition2D(seed, x * this.scale, y * this.scale)`
- **method** `ResultBuffer.ResultBuffer3d transition3D(int seed, double x, double y, double z)`  
  _public_
- **ctor** `transition3D(seed, x * this.scale, y * this.scale, z * this.scale)`

