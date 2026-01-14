# procedurallib/condition/BasicHeightThresholdInterpreter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/condition/BasicHeightThresholdInterpreter.java`

## Types

### class `BasicHeightThresholdInterpreter`

```java
public class BasicHeightThresholdInterpreter implements IHeightThresholdInterpreter /* */
```

#### Fields

- `float distance`
- `String ERROR_ARRAY_LENGTH`  
  _final_
- `int highestNonZero`  
  _final_
- `int highestNonZero`
- `int i`
- `float[] interpolatedThresholds`  
  _final_
- `int lowestNonOne`  
  _final_
- `int lowestNonOne`
- `float threshold`
- `int y`

#### Methods / Constructors

- **method** `public BasicHeightThresholdInterpreter(@Nonnull int[] positions, @Nonnull float[] thresholds, int length)`
- **ctor** `for(int y = 0; y < this.interpolatedThresholds.length; y++)`
- **ctor** `for(int i = 0; i < positions.length; i++)`
- **ctor** `for(; lowestNonOne < length && /* 39 */ this.interpolatedThresholds[lowestNonOne] >= 1.0F; lowestNonOne++)`
- **ctor** `for(; highestNonZero >= 0 && /* 47 */ this.interpolatedThresholds[highestNonZero] <= 0.0F; highestNonZero--)`
- **method** `double getContext(int seed, double x, double y)`  
  _public_
- **method** `int getHighestNonZero()`  
  _public_
- **method** `int getLength()`  
  _public_
- **method** `int getLowestNonOne()`  
  _public_
- **method** `float getThreshold(int seed, double x, double y, int height)`  
  _public_
- **method** `float getThreshold(int seed, double x, double y, int height, double context)`  
  _public_
- **ctor** `if(y < positions[i])`
- **ctor** `if(i == 0)`
- **ctor** `lerp(thresholds[i - 1], thresholds[i], distance)`
- **method** `String toString()`  
  _public_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_ARRAY_LENGTH`  
  _final_

