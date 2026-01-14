# procedurallib/property/RotateNoiseProperty.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/property/RotateNoiseProperty.java`

## Types

### class `RotateNoiseProperty`

```java
public class RotateNoiseProperty implements NoiseProperty
```

#### Fields

- `NoiseProperty noise`  
  _final_
- `double px`
- `double px`
- `double py`
- `double py`
- `double pz`
- `CoordinateRotator rotation`  
  _final_

#### Methods / Constructors

- **method** `double get(int seed, double x, double y)`  
  _public_
- **ctor** `get(seed, px, py)`
- **method** `double get(int seed, double x, double y, double z)`  
  _public_
- **ctor** `get(seed, px, py, pz)`
- **method** `public RotateNoiseProperty(NoiseProperty noise, CoordinateRotator rotation)`
- **ctor** `rotateX(x, y)`
- **ctor** `rotateX(x, y, z)`
- **ctor** `rotateY(x, y)`
- **ctor** `rotateY(x, y, z)`
- **ctor** `rotateZ(x, y, z)`
- **method** `String toString()`  
  _public_

