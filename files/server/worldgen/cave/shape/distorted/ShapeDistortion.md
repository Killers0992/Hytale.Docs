# server/worldgen/cave/shape/distorted/ShapeDistortion.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/ShapeDistortion.java`

## Types

### class `ShapeDistortion`

```java
public class ShapeDistortion
```

#### Fields

- `NoiseProperty ceilingNoise`  
  _final_
- `ShapeDistortion DEFAULT`  
  _final_
- `return DEFAULT`
- `NoiseProperty DEFAULT_NOISE`  
  _final_
- `NoiseProperty floorNoise`  
  _final_
- `NoiseProperty widthNoise`  
  _final_

#### Methods / Constructors

- **ctor** `get(seed, x, z)`
- **ctor** `get(seed, x, z)`
- **ctor** `get(seed, x, z)`
- **method** `double getCeilingFactor(int seed, double x, double z)`  
  _public_
- **method** `double getFloorFactor(int seed, double x, double z)`  
  _public_
- **method** `double getWidthFactor(int seed, double x, double z)`  
  _public_
- **ctor** `if(widthNoise == DEFAULT_NOISE && floorNoise == DEFAULT_NOISE && ceilingNoise == DEFAULT_NOISE)`
- **method** `ShapeDistortion of(@Nullable NoiseProperty widthNoise, @Nullable NoiseProperty floorNoise, @Nullable NoiseProperty ceilingNoise)`  
  _static_
- **method** `new ShapeDistortion(DEFAULT_NOISE, DEFAULT_NOISE, DEFAULT_NOISE)`
- **method** `public ShapeDistortion(NoiseProperty widthNoise, NoiseProperty floorNoise, NoiseProperty ceilingNoise)`
- **method** `new ShapeDistortion(widthNoise, floorNoise, ceilingNoise)`

