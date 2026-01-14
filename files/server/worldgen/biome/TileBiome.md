# server/worldgen/biome/TileBiome.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/biome/TileBiome.java`

## Types

### class `TileBiome`

```java
public class TileBiome extends Biome
```

#### Fields

- `TileBiome[] EMPTY_ARRAY`  
  _final_
- `double sizeModifier`  
  _final_
- `double weight`  
  _final_

#### Methods / Constructors

- **method** `double getSizeModifier()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **ctor** `super(id, name, interpolation, heightmapInterpreter, coverContainer, layerContainer, prefabContainer, tintContainer, environmentContainer, waterContainer, fadeContainer, heightmapNoise, mapColor)`
- **method** `public TileBiome(int id, String name, BiomeInterpolation interpolation, @Nonnull IHeightThresholdInterpreter heightmapInterpreter, CoverContainer coverContainer, LayerContainer layerContainer, PrefabContainer prefabContainer, TintContainer tintContainer, EnvironmentContainer environmentContainer, WaterContainer waterContainer, FadeContainer fadeContainer, NoiseProperty heightmapNoise, double weight, double sizeModifier, int mapColor)`
- **method** `String toString()`  
  _public_

