# server/worldgen/biome/CustomBiomeGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/biome/CustomBiomeGenerator.java`

## Types

### class `CustomBiomeGenerator`

```java
public class CustomBiomeGenerator
```

#### Fields

- `IIntCondition biomeMask`  
  _final_
- `double factor`
- `double noise`
- `NoiseProperty noiseProperty`  
  _final_
- `int priority`  
  _final_
- `IDoubleThreshold threshold`  
  _final_

#### Methods / Constructors

- **method** `public CustomBiomeGenerator(NoiseProperty noiseProperty, IDoubleThreshold threshold, IIntCondition biomeMask, int priority)`
- **ctor** `eval(d)`
- **ctor** `eval(index)`
- **ctor** `get(seed, x, z)`
- **ctor** `getMaskFactor(zoneResult)`
- **method** `int getPriority()`  
  _public_
- **method** `return isThreshold(noise, factor)`
- **method** `return isThreshold(noise)`
- **method** `boolean isThreshold(double d)`  
  _public_
- **method** `boolean isThreshold(double d, double factor)`  
  _public_
- **method** `boolean isValidParentBiome(int index)`  
  _public_
- **method** `boolean shouldGenerateAt(int seed, double x, double z, @Nonnull ZoneGeneratorResult zoneResult, @Nonnull Biome customBiome)`  
  _public_
- **method** `String toString()`  
  _public_

