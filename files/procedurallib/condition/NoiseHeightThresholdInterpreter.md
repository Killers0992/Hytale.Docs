# procedurallib/condition/NoiseHeightThresholdInterpreter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/condition/NoiseHeightThresholdInterpreter.java`

## Types

### class `NoiseHeightThresholdInterpreter`

```java
public class NoiseHeightThresholdInterpreter implements IHeightThresholdInterpreter /* */
```

#### Fields

- `float distance`
- `int highestNonZero`  
  _final_
- `int highestNonZero`
- `int i`
- `int i`
- `float[] keys`  
  _final_
- `int length`  
  _final_
- `int length`
- `< length`
- `int length`
- `int lowestNonOne`  
  _final_
- `int lowestNonOne`
- `NoiseProperty noise`  
  _final_
- `IHeightThresholdInterpreter[] values`  
  _final_

#### Methods / Constructors

- **ctor** `checkInterpreterLength(values)`
- **method** `void checkInterpreterLength(@Nonnull IHeightThresholdInterpreter[] values)`  
  _static_
- **ctor** `for(IHeightThresholdInterpreter value : values)`
- **ctor** `for(IHeightThresholdInterpreter value : values)`
- **ctor** `for(int i = 0; i < length; i++)`
- **ctor** `for(int i = 1; i < values.length; i++)`
- **ctor** `get(seed, x, y)`
- **method** `double getContext(int seed, double x, double y)`  
  _public_
- **ctor** `getHighestNonZero()`
- **method** `int getHighestNonZero()`  
  _public_
- **ctor** `getLength()`
- **method** `int getLength()`  
  _public_
- **ctor** `getLength()`
- **ctor** `getLowestNonOne()`
- **method** `int getLowestNonOne()`  
  _public_
- **method** `float getThreshold(int seed, double x, double z, int height)`  
  _public_
- **method** `float getThreshold(int seed, double x, double z, int height, double context)`  
  _public_
- **ctor** `getThreshold(seed, x, z, height)`
- **ctor** `getThreshold(seed, x, z, height)`
- **ctor** `if(context <= this.keys[i])`
- **ctor** `if(i == 0)`
- **method** `new IllegalStateException("Length of keys and values are different!")`
- **method** `new IllegalStateException("ThresholdKeyInterpreter have different size!")`
- **method** `float lerp(float from, float to, float t)`  
  _static_
- **method** `double noise(int seed, double x, double y)`  
  _protected_
- **method** `return noise(seed, x, y)`
- **method** `public NoiseHeightThresholdInterpreter(NoiseProperty noise, @Nonnull float[] keys, @Nonnull IHeightThresholdInterpreter[] values)`
- **method** `String toString()`  
  _public_

