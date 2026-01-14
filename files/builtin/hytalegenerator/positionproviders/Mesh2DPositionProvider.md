# builtin/hytalegenerator/positionproviders/Mesh2DPositionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/positionproviders/Mesh2DPositionProvider.java`

## Types

### class `Mesh2DPositionProvider`

```java
public class Mesh2DPositionProvider extends PositionProvider
```

#### Fields

- `Vector2d max2d`
- `Vector2d min2d`
- `PointProvider pointGenerator`  
  _final_
- `int y`  
  _final_

#### Methods / Constructors

- **ctor** `if(context.minInclusive.y > this.y || context.maxExclusive.y <= this.y)`
- **method** `public Mesh2DPositionProvider(@Nonnull PointProvider positionProvider, int y)`
- **method** `void positionsIn(@Nonnull PositionProvider.Context context)`  
  _public_
- **method** `new Vector2d(context.minInclusive.x, context.minInclusive.z)`
- **method** `new Vector2d(context.maxExclusive.x, context.maxExclusive.z)`

