# server/worldgen/loader/MaskProviderJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/MaskProviderJsonLoader.java`

## Types

### class `MaskProviderJsonLoader`

```java
public class MaskProviderJsonLoader extends JsonLoader<SeedStringResource, MaskProvider> /* */
```

#### Fields

- `Path file`  
  _final_
- `BufferedImage mask`
- `Vector2i worldOffset`  
  _final_
- `Vector2i zoomSize`  
  _final_

#### Methods / Constructors

- **ctor** `catch(Throwable e)`
- **ctor** `catch(IOException e)`
- **method** `MaskProvider load()`  
  _public_
- **method** `FuzzyZoom loadFuzzyZoom(@Nonnull BufferedImage mask)`  
  _protected_
- **ctor** `loadImage(this.file)`
- **method** `BufferedImage loadImage(@Nonnull Path file)`  
  _static_
- **method** `public MaskProviderJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, Path file, Vector2i zoomSize, Vector2i worldOffset)`

