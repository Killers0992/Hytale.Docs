# builtin/buildertools/tooloperations/transform/Mirror.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/tooloperations/transform/Mirror.java`

## Types

### class `Mirror`

```java
public class Mirror implements Transform
```

#### Fields

- `Axis axis`  
  _final_
- `return NONE`
- `return NONE`
- `Transform X`  
  _final_
- `return X`
- `return X`
- `Transform Y`  
  _final_
- `return Y`
- `return Y`
- `return Y`
- `Transform Z`  
  _final_
- `return Z`
- `return Z`

#### Methods / Constructors

- **method** `void apply(@Nonnull Vector3i vector3i)`  
  _public_
- **ctor** `flip(vector3i)`
- **method** `Transform forAxis(BrushAxis axis)`  
  _static_
- **method** `Transform forDirection(@Nonnull Vector3i direction)`  
  _static_
- **method** `return forDirection(direction, true)`
- **method** `Transform forDirection(@Nonnull Vector3i direction, boolean negativeY)`  
  _static_
- **ctor** `if(axis == BrushAxis.Z)`
- **method** `new Mirror(Axis.X)`
- **method** `new Mirror(Axis.Y)`
- **method** `new Mirror(Axis.Z)`
- **method** `private Mirror(Axis axis)`
- **method** `String toString()`  
  _public_

