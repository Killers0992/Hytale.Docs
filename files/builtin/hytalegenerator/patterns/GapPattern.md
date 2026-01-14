# builtin/hytalegenerator/patterns/GapPattern.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/patterns/GapPattern.java`

## Types

### class `GapPattern`

```java
public class GapPattern extends Pattern /* */
```

#### Fields

- `Vector3d anchor`
- `Pattern anchorPattern`  
  _private_
- `double anchorRoughness`  
  _private_
- `double anchorSize`  
  _private_
- `float angle`
- `List<List<PositionedPattern>> axisPositionedPatterns`  
  _private_
- `Pattern.Context childContext`
- `Vector3i childPosition`
- `int depthDown`  
  _private_
- `List<PositionedPattern> depthPositionedPatterns`  
  _private_
- `int depthUp`  
  _private_
- `return false`
- `return false`
- `Pattern gapPattern`  
  _private_
- `double gapSize`  
  _private_
- `double halfGap`
- `double halfWall`
- `int i`
- `int i`
- `Iterator<Float> iterator`
- `int j`
- `int j`
- `boolean matchesDirection`
- `Vector3i max`
- `Vector3i min`
- `Vector3d mov`
- `Pattern pattern`  
  _private_
- `Vector3i pointer`
- `Vector3d pointer`
- `Vector3i position`  
  _private_
- `List<PositionedPattern> positions`
- `ArrayList<PositionedPattern> positions`
- `return positions`
- `ArrayList<PositionedPattern> positions`
- `ArrayList<PositionedPattern> positions`
- `return positions`
- `HashSet<Vector3i> positionsSet`
- `SpaceSize readSpaceSize`  
  _private_
- `int s`
- `int steps`
- `< steps`
- `< steps`
- `< steps`
- `int stepsDown`
- `double stepSize`
- `int stepsUp`
- `return true`
- `ArrayList<PositionedPattern> uniquePositions`
- `return uniquePositions`
- `Vector3d wallTip`

#### Methods / Constructors

- **ctor** `add(positions)`
- **ctor** `add(1, 1, 1)`
- **ctor** `add(0, -1, 0)`
- **ctor** `add(0, 1, 0)`
- **ctor** `add(e)`
- **ctor** `add(e.position)`
- **ctor** `add(mov)`
- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `add(mov)`
- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `add(mov)`
- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `add(context.position)`
- **ctor** `add(context.position)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `PositionedPattern clone()`  
  _protected_
- **ctor** `Context(context)`
- **ctor** `floatValue()`
- **ctor** `for(Iterator<Float> iterator = angles.iterator()`
- **ctor** `for(List<PositionedPattern> direction : this.axisPositionedPatterns)`
- **ctor** `for(PositionedPattern pos : direction)`
- **ctor** `for(int i = 0; i < this.depthDown; i++)`
- **ctor** `for(int j = 0; j < this.depthUp; j++)`
- **ctor** `for(PositionedPattern e : positions)`
- **ctor** `for(int s = 0; s < steps; s++)`
- **ctor** `for(int i = 0; i < steps; i++)`
- **ctor** `for(int j = 0; j < steps; j++)`
- **ctor** `for(PositionedPattern entry : this.depthPositionedPatterns)`
- **ctor** `for(List<PositionedPattern> patternsInDirection : this.axisPositionedPatterns)`
- **ctor** `for(PositionedPattern entry : patternsInDirection)`
- **method** `public GapPattern(@Nonnull List<Float> angles, double gapSize, double anchorSize, double anchorRoughness, int depthDown, int depthUp, @Nonnull Pattern gapPattern, @Nonnull Pattern anchorPattern)`
- **method** `Pattern getPattern()`  
  _public_
- **method** `int getX()`  
  _public_
- **method** `int getY()`  
  _public_
- **method** `int getZ()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(gapSize < 0.0D || anchorSize < 0.0D || anchorRoughness < 0.0D || depthDown < 0 || depthUp < 0)`
- **ctor** `if(min == null)`
- **ctor** `if(max == null)`
- **method** `new IllegalArgumentException("negative sizes")`
- **method** `boolean matches(@Nonnull Pattern.Context context)`  
  _public_
- **ctor** `max(max, pos.position)`
- **ctor** `max(0.0D, halfGap)`
- **ctor** `min(min, pos.position)`
- **method** `public PositionedPattern(@Nonnull Pattern pattern, @Nonnull Vector3i position)`
- **method** `SpaceSize readSpace()`  
  _public_
- **ctor** `renderDepths()`
- **method** `List<PositionedPattern> renderDepths()`  
  _private_
- **method** `List<PositionedPattern> renderHalfPositions(float angle)`  
  _private_
- **ctor** `renderPositions(angle)`
- **method** `List<PositionedPattern> renderPositions(float angle)`  
  _private_
- **ctor** `rotateY(angle)`
- **ctor** `rotateY(1.5707964F)`
- **ctor** `scale(-1.0D)`
- **ctor** `setLength(stepSize)`
- **ctor** `setLength(this.gapSize / 2.0D)`
- **method** `new SpaceSize(min, max)`
- **method** `new Vector3d(0.5D, 0.5D, 0.5D)`
- **method** `new Vector3d(0.0D, 0.0D, -1.0D)`
- **method** `new Vector3i()`
- **method** `new Vector3i()`
- **method** `new Vector3i()`

### class `PositionedPattern`

```java
static class PositionedPattern
```

#### Fields

- `Pattern pattern`  
  _private_
- `Vector3i position`  
  _private_

#### Methods / Constructors

- **ctor** `clone()`
- **method** `PositionedPattern clone()`  
  _protected_
- **method** `Pattern getPattern()`  
  _public_
- **method** `int getX()`  
  _public_
- **method** `int getY()`  
  _public_
- **method** `int getZ()`  
  _public_
- **method** `public PositionedPattern(@Nonnull Pattern pattern, @Nonnull Vector3i position)`

