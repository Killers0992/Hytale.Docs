# builtin/hytalegenerator/biome/SimpleBiomeType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/biome/SimpleBiomeType.java`

## Types

### class `SimpleBiomeType`

```java
public class SimpleBiomeType implements BiomeType /* */
```

#### Fields

- `String biomeName`  
  _final_
- `EnvironmentProvider environmentProvider`  
  _final_
- `ArrayList<Assignments> list`
- `return list`
- `MaterialProvider<Material> materialProvider`  
  _final_
- `List<PropField> propFields`  
  _final_
- `Density terrainDensity`  
  _final_
- `TintProvider tintProvider`  
  _final_

#### Methods / Constructors

- **ctor** `add(propField)`
- **method** `void addPropFieldTo(@Nonnull PropField propField)`  
  _public_
- **ctor** `for(PropField f : this.propFields)`
- **method** `List<Assignments> getAllPropDistributions()`  
  _public_
- **method** `String getBiomeName()`  
  _public_
- **method** `EnvironmentProvider getEnvironmentProvider()`  
  _public_
- **method** `MaterialProvider<Material> getMaterialProvider()`  
  _public_
- **method** `List<PropField> getPropFields()`  
  _public_
- **method** `Density getTerrainDensity()`  
  _public_
- **method** `TintProvider getTintProvider()`  
  _public_
- **method** `public SimpleBiomeType(@Nonnull String biomeName, @Nonnull Density terrainDensity, @Nonnull MaterialProvider<Material> materialProvider, @Nonnull EnvironmentProvider environmentProvider, @Nonnull TintProvider tintProvider)`

