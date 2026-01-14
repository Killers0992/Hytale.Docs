# procedurallib/property/OffsetNoiseProperty.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/property/OffsetNoiseProperty.java`

## Types

### class `OffsetNoiseProperty`

```java
public class OffsetNoiseProperty implements NoiseProperty /* */
```

#### Fields

- `NoiseProperty noiseProperty`  
  _final_
- `double offsetX`  
  _final_
- `double offsetY`  
  _final_
- `double offsetZ`  
  _final_

#### Methods / Constructors

- **method** `double get(int seed, double x, double y)`  
  _public_
- **ctor** `get(seed, x + this.offsetX, y + this.offsetY)`
- **method** `double get(int seed, double x, double y, double z)`  
  _public_
- **ctor** `get(seed, x + this.offsetX, y + this.offsetY, z + this.offsetZ)`
- **method** `NoiseProperty getNoiseProperty()`  
  _public_
- **method** `double getOffsetX()`  
  _public_
- **method** `double getOffsetY()`  
  _public_
- **method** `double getOffsetZ()`  
  _public_
- **method** `public OffsetNoiseProperty(NoiseProperty noiseProperty, double offset)`
- **method** `public OffsetNoiseProperty(NoiseProperty noiseProperty, double offsetX, double offsetY, double offsetZ)`
- **ctor** `this(noiseProperty, offset, offset, offset)`
- **method** `String toString()`  
  _public_

