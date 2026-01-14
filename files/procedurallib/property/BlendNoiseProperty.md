# procedurallib/property/BlendNoiseProperty.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/property/BlendNoiseProperty.java`

## Types

### class `BlendNoiseProperty`

```java
public class BlendNoiseProperty implements NoiseProperty
```

#### Fields

- `NoiseProperty alpha`  
  _final_
- `double alpha`
- `double alpha`
- `int i`
- `int i`
- `int i`
- `double lower`
- `double lower`
- `NoiseProperty[] noises`  
  _final_
- `double[] normalize`  
  _transient_
- `double t`
- `double t`
- `double[] thresholds`  
  _final_
- `double upper`
- `double upper`

#### Methods / Constructors

- **method** `public BlendNoiseProperty(NoiseProperty alpha, NoiseProperty[] noises, double[] thresholds)`
- **ctor** `for(int i = 1; i < thresholds.length; i++)`
- **ctor** `for(int i = 1; i < this.noises.length; i++)`
- **ctor** `for(int i = 1; i < this.noises.length; i++)`
- **method** `double get(int seed, double x, double y)`  
  _public_
- **ctor** `get(seed, x, y)`
- **ctor** `get(seed, x, y)`
- **ctor** `get(seed, x, y)`
- **ctor** `get(seed, x, y)`
- **ctor** `get(seed, x, y)`
- **method** `double get(int seed, double x, double y, double z)`  
  _public_
- **ctor** `get(seed, x, y, z)`
- **ctor** `get(seed, x, y, z)`
- **ctor** `get(seed, x, y, z)`
- **ctor** `get(seed, x, y, z)`
- **ctor** `get(seed, x, y, z)`
- **ctor** `if(thresholds[i] <= thresholds[i - 1])`
- **ctor** `if(this.noises.length == 0)`
- **ctor** `if(alpha <= this.thresholds[0])`
- **ctor** `if(alpha >= this.thresholds[this.thresholds.length - 1])`
- **ctor** `if(alpha <= this.thresholds[i])`
- **ctor** `if(this.noises.length == 0)`
- **ctor** `if(alpha <= this.thresholds[0])`
- **ctor** `if(alpha >= this.thresholds[this.thresholds.length - 1])`
- **ctor** `if(alpha <= this.thresholds[i])`
- **method** `new IllegalStateException("Thresholds must be in ascending order")`
- **ctor** `lerp(lower, upper, t)`
- **ctor** `lerp(lower, upper, t)`

