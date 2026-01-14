# server/worldgen/zone/ZonePatternProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/zone/ZonePatternProvider.java`

## Types

### class `ZonePatternProvider`

```java
public class ZonePatternProvider
```

#### Fields

- `MaskProvider maskProvider`  
  _final_
- `MaskProvider maskProvider`
- `int max`
- `return max`
- `int maxExtent`  
  _final_
- `IPointGenerator pointGenerator`  
  _final_
- `FastRandom random`
- `Zone.UniqueCandidate[] uniqueZones`  
  _final_
- `ArrayList<Zone.Unique> uniqueZones`
- `ZoneColorMapping zoneColorMapping`  
  _final_
- `Zone[] zones`  
  _final_

#### Methods / Constructors

- **method** `ZonePatternGenerator createGenerator(int seed)`  
  _public_
- **method** `new FastRandom(seed)`
- **ctor** `for(Zone.UniqueCandidate uniqueZone : uniqueZones)`
- **ctor** `for(Zone zone : zones)`
- **ctor** `generateUniqueZones(seed, this.uniqueZones, random, uniqueZones)`
- **method** `MaskProvider getMaskProvider()`  
  _public_
- **ctor** `getMaxExtent(zones)`
- **method** `int getMaxExtent()`  
  _public_
- **method** `int getMaxExtent(@Nonnull Zone[] zones)`  
  _static_
- **method** `Zone[] getZones()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public ZonePatternProvider(IPointGenerator pointGenerator, Zone[] zones, Zone.UniqueCandidate[] uniqueZones, MaskProvider maskProvider, ZoneColorMapping zoneColorMapping)`

