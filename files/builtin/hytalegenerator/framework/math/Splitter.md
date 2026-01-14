# builtin/hytalegenerator/framework/math/Splitter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/framework/math/Splitter.java`

## Types

### class `Splitter`

```java
public class Splitter
```

#### Fields

- `int i`
- `int i`
- `int i`
- `int max`
- `int max`  
  _final_
- `int maxX`  
  _final_
- `int maxZ`  
  _final_
- `int min`
- `int min`  
  _final_
- `int minX`  
  _final_
- `int minZ`  
  _final_
- `int o`
- `int o`
- `Range[] output`
- `return output`
- `Area[] output`
- `return output`
- `Area[] output`
- `return output`
- `int pieceSize`
- `Range[] ranges`
- `Range[] ranges`
- `Range[] rangesX`
- `Range[] rangesX`
- `Range[] rangesZ`
- `Range[] rangesZ`
- `int size`
- `int sizeX`
- `int sizeX`
- `int sizeZ`
- `int sizeZ`

#### Methods / Constructors

- **method** `new Area(x.min, range.min, x.max, range.max)`
- **method** `new Area(x.min, range.min, x.max, range.max)`
- **method** `public Area(int minX, int minZ, int maxX, int maxZ)`
- **ctor** `for(int i = 0; i < output.length; i++)`
- **ctor** `for(Range x : rangesX)`
- **ctor** `for(Range x : rangesX)`
- **ctor** `for(Range range : rangesZ)`
- **ctor** `for(int i = 0; i < ranges.length; i++)`
- **ctor** `for(int i = 0; i < ranges.length; i++)`
- **ctor** `if(pieces % 3 == 0)`
- **method** `else if(pieces % 2 == 0)`
- **method** `new IllegalArgumentException("negative number of pieces")`
- **method** `new IllegalArgumentException("negative number of pieces")`
- **method** `new IllegalArgumentException("negative number of pieces")`
- **method** `new IllegalArgumentException("max smaller than min")`
- **method** `new IllegalArgumentException("max smaller than min")`
- **ctor** `min(i * pieceSize + range.min, range.max)`
- **ctor** `min(min + pieceSize, range.max)`
- **method** `new Range(min, max)`
- **method** `public Range(int min, int max)`
- **method** `Range[] split(@Nonnull Range range, int pieces)`  
  _static_
- **method** `Area[] split(@Nonnull Area area, int pieces)`  
  _static_
- **method** `Area[] splitX(@Nonnull Area area, int pieces)`  
  _static_
- **method** `String toString()`  
  _public_

### class `Area`

```java
static class Area
```

#### Fields

- `int maxX`  
  _final_
- `int maxZ`  
  _final_
- `int minX`  
  _final_
- `int minZ`  
  _final_

#### Methods / Constructors

- **method** `public Area(int minX, int minZ, int maxX, int maxZ)`
- **method** `new IllegalArgumentException("max smaller than min")`
- **method** `String toString()`  
  _public_

### class `Range`

```java
static class Range
```

#### Fields

- `int max`  
  _final_
- `int min`  
  _final_

#### Methods / Constructors

- **method** `new IllegalArgumentException("max smaller than min")`
- **method** `public Range(int min, int max)`

