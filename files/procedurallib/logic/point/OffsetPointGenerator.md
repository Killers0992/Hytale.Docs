# procedurallib/logic/point/OffsetPointGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/point/OffsetPointGenerator.java`

## Types

### class `OffsetPointGenerator`

```java
public class OffsetPointGenerator implements IPointGenerator
```

#### Fields

- `IPointGenerator generator`  
  _final_
- `double offsetX`  
  _final_
- `double offsetY`  
  _final_
- `double offsetZ`  
  _final_

#### Methods / Constructors

- **method** `void collect(int seed, double minX, double minY, double maxX, double maxY, @Nonnull IPointGenerator.PointConsumer2d consumer)`  
  _public_
- **method** `double getInterval()`  
  _public_
- **ctor** `getInterval()`
- **method** `double getOffsetX()`  
  _public_
- **method** `double getOffsetY()`  
  _public_
- **method** `double getOffsetZ()`  
  _public_
- **method** `ResultBuffer.ResultBuffer2d nearest2D(int seed, double x, double y)`  
  _public_
- **ctor** `nearest2D(seed, x + this.offsetX, y + this.offsetY)`
- **method** `ResultBuffer.ResultBuffer3d nearest3D(int seed, double x, double y, double z)`  
  _public_
- **ctor** `nearest3D(seed, x + this.offsetX, y + this.offsetY, z + this.offsetZ)`
- **method** `public OffsetPointGenerator(IPointGenerator generator, double offsetX, double offsetY, double offsetZ)`
- **method** `ResultBuffer.ResultBuffer2d transition2D(int seed, double x, double y)`  
  _public_
- **ctor** `transition2D(seed, x + this.offsetX, y + this.offsetY)`
- **method** `ResultBuffer.ResultBuffer3d transition3D(int seed, double x, double y, double z)`  
  _public_
- **ctor** `transition3D(seed, x + this.offsetX, y + this.offsetY, z + this.offsetZ)`

