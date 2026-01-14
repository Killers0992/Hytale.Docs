# server/worldgen/zone/ZonePatternGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/zone/ZonePatternGenerator.java`

## Types

### class `ZonePatternGenerator`

```java
public class ZonePatternGenerator
```

#### Fields

- `ResultBuffer.ResultBuffer2d buf`
- `double distance`
- `int index`
- `int mask`
- `MaskProvider maskProvider`  
  _final_
- `IPointGenerator pointGenerator`  
  _final_
- `return result`
- `double rx`
- `double rz`
- `Zone.Unique[] uniqueZones`  
  _final_
- `Zone[] zoneArr`
- `ZoneColorMapping zoneColorMapping`  
  _final_
- `Zone[] zones`  
  _final_

#### Methods / Constructors

- **ctor** `distance(rx, rz)`
- **method** `new Error("Unknown zone colour mapping for mask: " + mask)`
- **method** `ZoneGeneratorResult generate(int seed, double x, double z)`  
  _public_
- **method** `ZoneGeneratorResult generate(int seed, double x, double z, @Nonnull ZoneGeneratorResult result)`  
  _public_
- **ctor** `get(mask)`
- **method** `Zone.Unique[] getUniqueZones()`  
  _public_
- **ctor** `getX(seed, x, z)`
- **ctor** `getY(seed, x, z)`
- **ctor** `getZone(seed, x, z, result, zoneArr)`
- **method** `void getZone(int seed, double x, double z, @Nonnull ZoneGeneratorResult result, @Nonnull Zone[] zoneArr)`  
  _protected_
- **method** `Zone[] getZones()`  
  _public_
- **ctor** `if(zoneArr.length == 1)`
- **ctor** `nearest2D(seed, x, z)`
- **ctor** `setBorderDistance(distance)`
- **ctor** `setBorderDistance(buf.distance)`
- **ctor** `setZone(zoneArr[0])`
- **ctor** `setZone(zoneArr[index])`
- **method** `String toString()`  
  _public_
- **method** `public ZonePatternGenerator(IPointGenerator pointGenerator, Zone[] zones, Zone.Unique[] uniqueZones, MaskProvider maskProvider, ZoneColorMapping zoneColorMapping)`

