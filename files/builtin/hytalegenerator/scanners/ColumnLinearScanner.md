# builtin/hytalegenerator/scanners/ColumnLinearScanner.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/scanners/ColumnLinearScanner.java`

## Types

### class `ColumnLinearScanner`

```java
public class ColumnLinearScanner extends Scanner /* */
```

#### Fields

- `BiDouble2DoubleFunction baseHeightFunction`  
  _final_
- `int bedY`
- `boolean isRelativeToPosition`  
  _final_
- `int maxY`  
  _final_
- `int minY`  
  _final_
- `Pattern.Context patternContext`
- `Vector3i patternPosition`
- `int resultsCap`  
  _final_
- `< scanMaxY`
- `SpaceSize scanSpaceSize`  
  _final_
- `boolean topDownOrder`  
  _final_
- `ArrayList<Vector3i> validPositions`
- `return validPositions`
- `return validPositions`
- `return validPositions`

#### Methods / Constructors

- **ctor** `apply(context.position.x, context.position.z)`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `public ColumnLinearScanner(int minY, int maxY, int resultsCap, boolean topDownOrder, boolean isRelativeToPosition, @Nullable BiDouble2DoubleFunction baseHeightFunction)`
- **ctor** `Context(patternPosition, context.materialSpace, context.workerId)`
- **ctor** `for(patternPosition.y = scanMaxY - 1; patternPosition.y >= scanMinY; patternPosition.y--)`
- **ctor** `for(patternPosition.y = scanMinY; patternPosition.y < scanMaxY; patternPosition.y++)`
- **ctor** `if(this.isRelativeToPosition)`
- **method** `else if(this.baseHeightFunction != null)`
- **ctor** `if(this.topDownOrder)`
- **method** `new IllegalArgumentException()`
- **method** `List<Vector3i> scan(@Nonnull Scanner.Context context)`  
  _public_
- **method** `SpaceSize scanSpace()`  
  _public_

