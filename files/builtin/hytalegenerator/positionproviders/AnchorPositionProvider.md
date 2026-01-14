# builtin/hytalegenerator/positionproviders/AnchorPositionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/positionproviders/AnchorPositionProvider.java`

## Types

### class `AnchorPositionProvider`

```java
public class AnchorPositionProvider extends PositionProvider /* */
```

#### Fields

- `Vector3d anchor`
- `PositionProvider.Context childContext`
- `boolean isReversed`  
  _final_
- `Vector3d offsetMax`
- `Vector3d offsetMin`
- `PositionProvider positionProvider`  
  _final_

#### Methods / Constructors

- **ctor** `accept(newPoint)`
- **ctor** `add(anchor)`
- **ctor** `addScaled(anchor, -1.0D)`
- **ctor** `addScaled(anchor, -1.0D)`
- **ctor** `addScaled(anchor, -1.0D)`
- **method** `public AnchorPositionProvider(@Nonnull PositionProvider positionProvider, boolean isReversed)`
- **ctor** `Context(offsetMin, offsetMax, p -> { Vector3d newPoint = p.clone()`
- **ctor** `if(anchor == null)`
- **ctor** `if(this.isReversed)`
- **method** `void positionsIn(@Nonnull PositionProvider.Context context)`  
  _public_
- **ctor** `positionsIn(childContext)`

