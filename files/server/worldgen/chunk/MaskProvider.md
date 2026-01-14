# server/worldgen/chunk/MaskProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/chunk/MaskProvider.java`

## Types

### class `MaskProvider`

```java
public class MaskProvider
```

#### Fields

- `FuzzyZoom fuzzyZoom`  
  _final_

#### Methods / Constructors

- **method** `double distance(double x, double y)`  
  _public_
- **ctor** `distance(x, y)`
- **ctor** `generate(x, y)`
- **method** `Zone.UniqueCandidate[] generateUniqueZoneCandidates(Zone.UniqueEntry[] entries, int maxPositions)`  
  _public_
- **ctor** `generateUniqueZoneCandidates(entries, maxPositions)`
- **method** `MaskProvider generateUniqueZones(int seed, Zone.UniqueCandidate[] candidates, FastRandom random, List<Zone.Unique> zones)`  
  _public_
- **method** `int get(int seed, double x, double y)`  
  _public_
- **method** `FuzzyZoom getFuzzyZoom()`  
  _public_
- **method** `double getX(int seed, double x, double y)`  
  _public_
- **ctor** `getX(seed, x, y)`
- **method** `double getY(int seed, double x, double y)`  
  _public_
- **ctor** `getY(seed, x, y)`
- **method** `boolean inBounds(double x, double y)`  
  _public_
- **ctor** `inBounds(x, y)`
- **method** `public MaskProvider(FuzzyZoom fuzzyZoom)`
- **method** `String toString()`  
  _public_

