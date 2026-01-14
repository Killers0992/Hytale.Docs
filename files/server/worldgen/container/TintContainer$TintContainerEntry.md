# server/worldgen/container/TintContainer$TintContainerEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/TintContainer$TintContainerEntry.java`

## Types

### class `TintContainerEntry`

```java
public class TintContainerEntry
```

#### Fields

- `IWeightedMap<Integer> colorMapping`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `NoiseProperty valueNoise`  
  _final_

#### Methods / Constructors

- **ctor** `eval(seed, x, z)`
- **method** `int getTintColorAt(int seed, int x, int z)`  
  _public_
- **ctor** `intValue()`
- **method** `boolean shouldGenerate(int seed, int x, int z)`  
  _public_
- **method** `public TintContainerEntry(IWeightedMap<Integer> colorMapping, NoiseProperty valueNoise, ICoordinateCondition mapCondition)`
- **method** `String toString()`  
  _public_

