# builtin/hytalegenerator/positionproviders/BaseHeightPositionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/positionproviders/BaseHeightPositionProvider.java`

## Types

### class `BaseHeightPositionProvider`

```java
public class BaseHeightPositionProvider extends PositionProvider /* */
```

#### Fields

- `BiDouble2DoubleFunction baseHeightFunction`  
  _final_
- `PositionProvider.Context childContext`
- `double maxYInput`  
  _final_
- `double minYInput`  
  _final_
- `Vector3d offsetP`
- `PositionProvider positionProvider`  
  _final_

#### Methods / Constructors

- **ctor** `accept(offsetP)`
- **ctor** `apply(position.x, position.z)`
- **method** `public BaseHeightPositionProvider(@Nonnull BiDouble2DoubleFunction baseHeightFunction, @Nonnull PositionProvider positionProvider, double minYInput, double maxYInput)`
- **ctor** `clone()`
- **ctor** `Context(context)`
- **ctor** `max(minYInput, maxYInput)`
- **method** `void positionsIn(@Nonnull PositionProvider.Context context)`  
  _public_
- **ctor** `positionsIn(childContext)`

