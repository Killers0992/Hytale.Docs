# server/worldgen/loader/biome/BiomePatternGeneratorJsonLoader$LoadedPointGeneratorDistanceFunction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/biome/BiomePatternGeneratorJsonLoader$LoadedPointGeneratorDistanceFunction.java`

## Types

### class `LoadedPointGeneratorDistanceFunction`

```java
class LoadedPointGeneratorDistanceFunction implements PointDistanceFunction /* */
```

#### Fields

- `PointDistanceFunction distanceFunction`  
  _final_
- `BiomePatternGeneratorJsonLoader.ISizeModifierProvider sizeModifierProvider`  
  _final_

#### Methods / Constructors

- **method** `double distance2D(double deltaX, double deltaY)`  
  _public_
- **ctor** `distance2D(deltaX, deltaY)`
- **method** `double distance2D(int seed, int cellX, int cellY, double cellCentreX, double cellCentreY, double deltaX, double deltaY)`  
  _public_
- **method** `double distance3D(double deltaX, double deltaY, double deltaZ)`  
  _public_
- **ctor** `distance3D(deltaX, deltaY, deltaZ)`
- **method** `double distance3D(int seed, int cellX, int cellY, int cellZ, double cellCentreX, double cellCentreY, double cellCentreZ, double deltaX, double deltaY, double deltaZ)`  
  _public_
- **ctor** `distance3D(seed, cellX, cellY, cellZ, cellCentreX, cellCentreY, cellCentreZ, deltaX, deltaY, deltaZ)`
- **ctor** `get(seed, cellX, cellY)`
- **method** `public LoadedPointGeneratorDistanceFunction(BiomePatternGeneratorJsonLoader.ISizeModifierProvider sizeModifierProvider, PointDistanceFunction distanceFunction)`

