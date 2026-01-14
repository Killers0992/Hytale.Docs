# server/worldgen/cave/shape/distorted/AbstractDistortedShape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/AbstractDistortedShape.java`

## Types

### class `AbstractDistortedShape`

```java
abstract class AbstractDistortedShape implements DistortedShape
```

#### Fields

- `int highBoundX`  
  _final_
- `int highBoundY`  
  _final_
- `int highBoundZ`  
  _final_
- `int lowBoundX`  
  _final_
- `int lowBoundY`  
  _final_
- `int lowBoundZ`  
  _final_
- `double PITCH_MAX`  
  _final_
- `double PITCH_MIN`  
  _final_

#### Methods / Constructors

- **method** `public AbstractDistortedShape(@Nonnull Vector3d o, double radiusX, double radiusY, double radiusZ)`
- **method** `public AbstractDistortedShape(@Nonnull Vector3d o, @Nonnull Vector3d v, double width, double height)`
- **ctor** `ceil(o.x + radiusX)`
- **ctor** `ceil(o.y + radiusY)`
- **ctor** `ceil(o.z + radiusZ)`
- **ctor** `clamp(pitch, PITCH_MIN, PITCH_MAX)`
- **method** `double clampPitch(double pitch)`  
  _static_
- **ctor** `floor(o.x - radiusX)`
- **ctor** `floor(o.y - radiusY)`
- **ctor** `floor(o.z - radiusZ)`
- **method** `int getHighBoundX()`  
  _public_
- **method** `int getHighBoundY()`  
  _public_
- **method** `int getHighBoundZ()`  
  _public_
- **method** `int getLowBoundX()`  
  _public_
- **method** `int getLowBoundY()`  
  _public_
- **method** `int getLowBoundZ()`  
  _public_
- **ctor** `toRadians(5.0D)`
- **ctor** `toRadians(175.0D)`

