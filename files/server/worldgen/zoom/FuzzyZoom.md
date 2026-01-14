# server/worldgen/zoom/FuzzyZoom.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/zoom/FuzzyZoom.java`

## Types

### class `FuzzyZoom`

```java
public class FuzzyZoom
```

#### Fields

- `ExactZoom exactZoom`  
  _final_
- `ICoordinateRandomizer randomizer`  
  _final_

#### Methods / Constructors

- **method** `double distance(double x, double y)`  
  _public_
- **ctor** `distanceToNextPixel(x, y)`
- **method** `new ExactZoom(source, zoomX, zoomY, offsetX, offsetY)`
- **method** `public FuzzyZoom(ICoordinateRandomizer randomizer, @Nonnull PixelProvider source, double zoomX, double zoomY, int offsetX, int offsetY)`
- **method** `public FuzzyZoom(ICoordinateRandomizer randomizer, ExactZoom exactZoom)`
- **method** `int generate(double x, double y)`  
  _public_
- **ctor** `generate(x, y)`
- **method** `Zone.UniqueCandidate[] generateUniqueZoneCandidates(Zone.UniqueEntry[] entries, int maxPositions)`  
  _public_
- **ctor** `generateUniqueZoneCandidates(entries, maxPositions)`
- **method** `FuzzyZoom generateUniqueZones(Zone.UniqueCandidate[] candidates, FastRandom random, List<Zone.Unique> zones)`  
  _public_
- **method** `ExactZoom getExactZoom()`  
  _public_
- **method** `double getX(int seed, double x, double y)`  
  _public_
- **method** `double getY(int seed, double x, double y)`  
  _public_
- **method** `boolean inBounds(double x, double y)`  
  _public_
- **ctor** `inBounds(x, y)`
- **ctor** `randomDoubleX(seed, x, y)`
- **ctor** `randomDoubleY(seed, x, y)`
- **method** `String toString()`  
  _public_

