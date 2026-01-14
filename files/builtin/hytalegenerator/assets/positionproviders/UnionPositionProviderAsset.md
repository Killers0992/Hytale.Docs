# builtin/hytalegenerator/assets/positionproviders/UnionPositionProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/positionproviders/UnionPositionProviderAsset.java`

## Types

### class `UnionPositionProviderAsset`

```java
public class UnionPositionProviderAsset extends PositionProviderAsset /* */
```

#### Fields

- `BuilderCodec<UnionPositionProviderAsset> CODEC`  
  _final_
- `ArrayList<PositionProvider> list`
- `PositionProvider positionProvider`
- `PositionProviderAsset[] positionProviderAssets`  
  _private_

#### Methods / Constructors

- **ctor** `add(positionProvider)`
- **ctor** `build()`
- **method** `PositionProvider build(@Nonnull PositionProviderAsset.Argument argument)`  
  _public_
- **ctor** `build(argument)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `for(PositionProviderAsset asset : this.positionProviderAssets)`
- **ctor** `noPositionProvider()`
- **method** `new UnionPositionProvider(list)`

