# server/worldgen/container/EnvironmentContainer$EnvironmentContainerEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/EnvironmentContainer$EnvironmentContainerEntry.java`

## Types

### class `EnvironmentContainerEntry`

```java
public class EnvironmentContainerEntry
```

#### Fields

- `EnvironmentContainerEntry[] EMPTY_ARRAY`  
  _final_
- `IWeightedMap<Integer> environmentMapping`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `NoiseProperty valueNoise`  
  _final_

#### Methods / Constructors

- **method** `public EnvironmentContainerEntry(IWeightedMap<Integer> environmentMapping, NoiseProperty valueNoise, ICoordinateCondition mapCondition)`
- **ctor** `eval(seed, x, z)`
- **method** `int getEnvironmentAt(int seed, int x, int z)`  
  _public_
- **ctor** `intValue()`
- **method** `boolean shouldGenerate(int seed, int x, int z)`  
  _public_
- **method** `String toString()`  
  _public_

