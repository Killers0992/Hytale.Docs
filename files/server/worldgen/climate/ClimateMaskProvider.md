# server/worldgen/climate/ClimateMaskProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/climate/ClimateMaskProvider.java`

## Types

### class `ClimateMaskProvider`

```java
public class ClimateMaskProvider extends MaskProvider
```

#### Fields

- `ClimateNoise.Buffer buffer`
- `ClimateNoise.Buffer buffer`
- `FuzzyZoom EMPTY_ZOOM`  
  _final_
- `ClimateGraph graph`  
  _final_
- `int id`
- `ClimateNoise noise`  
  _final_
- `ICoordinateRandomizer randomizer`  
  _final_
- `return this`
- `return true`
- `int unique`
- `return unique`
- `UniqueClimateGenerator uniqueGenerator`  
  _final_

#### Methods / Constructors

- **method** `public ClimateMaskProvider(@Nonnull ICoordinateRandomizer randomizer, @Nonnull ClimateNoise noise, @Nonnull ClimateGraph graph, @Nonnull UniqueClimateGenerator uniqueGenerator)`
- **method** `private ClimateMaskProvider(@Nonnull ClimateMaskProvider other, @Nonnull UniqueClimateGenerator uniqueGenerator)`
- **ctor** `color(id, this.graph)`
- **method** `double distance(double x, double y)`  
  _public_
- **ctor** `generate(seed, x, y, buffer, this.graph)`
- **method** `Zone.UniqueCandidate[] generateUniqueZoneCandidates(Zone.UniqueEntry[] entries, int maxPositions)`  
  _public_
- **method** `MaskProvider generateUniqueZones(int seed, @Nonnull Zone.UniqueCandidate[] candidates, @Nonnull FastRandom random, @Nonnull List<Zone.Unique> collector)`  
  _public_
- **method** `int get(int seed, double x, double y)`  
  _public_
- **ctor** `getCandidates(zoneLookup)`
- **method** `ClimateGraph getGraph()`  
  _public_
- **method** `Zone.UniqueCandidate[] getUniqueZoneCandidates(Map<String, Zone> zoneLookup)`  
  _public_
- **method** `double getX(int seed, double x, double y)`  
  _public_
- **method** `double getY(int seed, double x, double y)`  
  _public_
- **ctor** `if(unique != -1)`
- **ctor** `if(candidates.length == 0)`
- **method** `boolean inBounds(double x, double y)`  
  _public_
- **ctor** `randomDoubleX(seed, x, y)`
- **ctor** `randomDoubleY(seed, x, y)`
- **ctor** `super(EMPTY_ZOOM)`
- **ctor** `super(EMPTY_ZOOM)`

