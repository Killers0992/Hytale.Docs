# procedurallib/property/ScaleNoiseProperty.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/property/ScaleNoiseProperty.java`

## Types

### class `ScaleNoiseProperty`

```java
public class ScaleNoiseProperty implements NoiseProperty /* */
```

#### Fields

- `NoiseProperty noiseProperty`  
  _final_
- `double scaleX`  
  _final_
- `double scaleY`  
  _final_
- `double scaleZ`  
  _final_

#### Methods / Constructors

- **method** `double get(int seed, double x, double y)`  
  _public_
- **ctor** `get(seed, x * this.scaleX, y * this.scaleY)`
- **method** `double get(int seed, double x, double y, double z)`  
  _public_
- **ctor** `get(seed, x * this.scaleX, y * this.scaleY, z * this.scaleZ)`
- **method** `NoiseProperty getNoiseProperty()`  
  _public_
- **method** `double getScaleX()`  
  _public_
- **method** `double getScaleY()`  
  _public_
- **method** `double getScaleZ()`  
  _public_
- **method** `public ScaleNoiseProperty(NoiseProperty noiseProperty, double scale)`
- **method** `public ScaleNoiseProperty(NoiseProperty noiseProperty, double scaleX, double scaleY, double scaleZ)`
- **ctor** `this(noiseProperty, scale, scale, scale)`
- **method** `String toString()`  
  _public_

