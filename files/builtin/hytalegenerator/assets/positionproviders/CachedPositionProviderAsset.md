# builtin/hytalegenerator/assets/positionproviders/CachedPositionProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/positionproviders/CachedPositionProviderAsset.java`

## Types

### class `CachedPositionProviderAsset`

```java
public class CachedPositionProviderAsset extends PositionProviderAsset /* */
```

#### Fields

- `int cacheSize`  
  _private_
- `PositionProviderAsset childAsset`  
  _private_
- `PositionProvider childPositions`
- `BuilderCodec<CachedPositionProviderAsset> CODEC`  
  _final_
- `CachedPositionProvider instance`
- `int sectionSize`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `PositionProvider build(@Nonnull PositionProviderAsset.Argument argument)`  
  _public_
- **ctor** `build(argument)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ListPositionProviderAsset()`
- **ctor** `noPositionProvider()`

