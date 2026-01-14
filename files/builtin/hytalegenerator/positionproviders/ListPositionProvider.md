# builtin/hytalegenerator/positionproviders/ListPositionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/positionproviders/ListPositionProvider.java`

## Types

### class `ListPositionProvider`

```java
public class ListPositionProvider extends PositionProvider /* */
```

#### Fields

- `ListPositionProvider instance`
- `return instance`
- `ListPositionProvider instance`
- `return instance`
- `List<Vector3d> positions3d`  
  _private_
- `List<Vector3i> positions3i`  
  _private_

#### Methods / Constructors

- **ctor** `accept(p)`
- **ctor** `addAll(positions3i)`
- **ctor** `addAll(positions3d)`
- **ctor** `for(Vector3d p : this.positions3d)`
- **method** `ListPositionProvider from3d(@Nonnull List<Vector3d> positions3d)`  
  _static_
- **method** `ListPositionProvider from3i(@Nonnull List<Vector3i> positions3i)`  
  _static_
- **method** `new ListPositionProvider()`
- **method** `new ListPositionProvider()`
- **method** `void positionsIn(@Nonnull PositionProvider.Context context)`  
  _public_

