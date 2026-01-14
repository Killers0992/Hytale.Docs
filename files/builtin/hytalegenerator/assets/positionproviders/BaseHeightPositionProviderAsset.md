# builtin/hytalegenerator/assets/positionproviders/BaseHeightPositionProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/positionproviders/BaseHeightPositionProviderAsset.java`

## Types

### class `BaseHeightPositionProviderAsset`

```java
public class BaseHeightPositionProviderAsset extends PositionProviderAsset /* */
```

#### Fields

- `String bedName`  
  _private_
- `BuilderCodec<BaseHeightPositionProviderAsset> CODEC`  
  _final_
- `BaseHeightReference heightDataLayer`
- `BiDouble2DoubleFunction heightFunction`
- `double maxYRead`  
  _private_
- `double minYRead`  
  _private_
- `PositionProvider positionProvider`
- `PositionProviderAsset positionProviderAsset`  
  _private_

#### Methods / Constructors

- **method** `new BaseHeightPositionProvider(heightFunction, positionProvider, this.minYRead, this.maxYRead)`
- **ctor** `build()`
- **method** `PositionProvider build(@Nonnull PositionProviderAsset.Argument argument)`  
  _public_
- **ctor** `build(argument)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `getHeightFunction()`
- **ctor** `getLayerWithName(this.bedName, BaseHeightReference.class)`
- **ctor** `if(heightDataLayer == null)`
- **method** `new ListPositionProviderAsset()`
- **ctor** `log("Couldn't height data layer with name \"" + this.bedName + "\", the positions will not be offset by the bed.")`
- **ctor** `noPositionProvider()`

