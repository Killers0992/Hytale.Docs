# server/worldgen/biome/Biome.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/biome/Biome.java`

## Types

### class `Biome`

```java
abstract class Biome
```

#### Fields

- `CoverContainer coverContainer`  
  _final_
- `EnvironmentContainer environmentContainer`  
  _final_
- `FadeContainer fadeContainer`  
  _final_
- `IHeightThresholdInterpreter heightmapInterpreter`  
  _final_
- `NoiseProperty heightmapNoise`  
  _final_
- `int id`  
  _final_
- `BiomeInterpolation interpolation`  
  _final_
- `LayerContainer layerContainer`  
  _final_
- `int mapColor`  
  _final_
- `String name`  
  _final_
- `PrefabContainer prefabContainer`  
  _final_
- `TintContainer tintContainer`  
  _final_
- `WaterContainer waterContainer`  
  _final_

#### Methods / Constructors

- **method** `public Biome(int id, String name, BiomeInterpolation interpolation, @Nonnull IHeightThresholdInterpreter heightmapInterpreter, CoverContainer coverContainer, LayerContainer layerContainer, PrefabContainer prefabContainer, TintContainer tintContainer, EnvironmentContainer environmentContainer, WaterContainer waterContainer, FadeContainer fadeContainer, NoiseProperty heightmapNoise, int mapColor)`
- **method** `CoverContainer getCoverContainer()`  
  _public_
- **method** `EnvironmentContainer getEnvironmentContainer()`  
  _public_
- **method** `FadeContainer getFadeContainer()`  
  _public_
- **method** `IHeightThresholdInterpreter getHeightmapInterpreter()`  
  _public_
- **method** `NoiseProperty getHeightmapNoise()`  
  _public_
- **method** `int getId()`  
  _public_
- **method** `BiomeInterpolation getInterpolation()`  
  _public_
- **method** `LayerContainer getLayerContainer()`  
  _public_
- **method** `int getMapColor()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `PrefabContainer getPrefabContainer()`  
  _public_
- **method** `TintContainer getTintContainer()`  
  _public_
- **method** `WaterContainer getWaterContainer()`  
  _public_
- **method** `int hashCode()`  
  _public_

