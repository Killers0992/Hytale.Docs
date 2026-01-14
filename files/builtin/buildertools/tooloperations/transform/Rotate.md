# builtin/buildertools/tooloperations/transform/Rotate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/tooloperations/transform/Rotate.java`

## Types

### class `Rotate`

```java
public class Rotate implements Transform
```

#### Fields

- `Axis axis`  
  _final_
- `Transform FACING_EAST`  
  _final_
- `Transform FACING_NORTH`  
  _final_
- `Transform FACING_SOUTH`  
  _final_
- `Transform FACING_WEST`  
  _final_
- `int i`
- `return NONE`
- `return NONE`
- `return rotate0`
- `return rotate180`
- `return rotate270`
- `return rotate90`
- `int rotations`  
  _final_
- `int rotations`
- `Transform X_180`  
  _final_
- `Transform X_270`  
  _final_
- `Transform X_90`  
  _final_
- `Transform Y_180`  
  _final_
- `Transform Y_270`  
  _final_
- `Transform Y_90`  
  _final_
- `Transform Z_180`  
  _final_
- `Transform Z_270`  
  _final_
- `Transform Z_90`  
  _final_

#### Methods / Constructors

- **method** `void apply(@Nonnull Vector3i vector3i)`  
  _public_
- **ctor** `floorMod(angle, 360)`
- **ctor** `for(int i = 0; i < this.rotations; i++)`
- **method** `Transform forAxisAndAngle(BrushAxis axis, Rotation angle)`  
  _static_
- **method** `Transform forDirection(@Nonnull Vector3i direction, Rotation angle)`  
  _static_
- **ctor** `if(this.rotations == 1)`
- **method** `else if(this.rotations > 1)`
- **ctor** `if(axis == BrushAxis.Z)`
- **ctor** `if(angle == Rotation.TwoSeventy)`
- **ctor** `rotate(vector3i)`
- **ctor** `rotate(vector3i)`
- **method** `new Rotate(Axis.X, 90)`
- **method** `new Rotate(Axis.X, 180)`
- **method** `new Rotate(Axis.X, 270)`
- **method** `new Rotate(Axis.Y, 90)`
- **method** `new Rotate(Axis.Y, 180)`
- **method** `new Rotate(Axis.Y, 270)`
- **method** `new Rotate(Axis.Z, 90)`
- **method** `new Rotate(Axis.Z, 180)`
- **method** `new Rotate(Axis.Z, 270)`
- **method** `public Rotate(Axis axis)`
- **method** `public Rotate(Axis axis, int angle)`
- **method** `return selectRotation(angle, FACING_WEST, FACING_NORTH, FACING_EAST, FACING_SOUTH)`
- **method** `return selectRotation(angle, FACING_EAST, FACING_SOUTH, FACING_WEST, FACING_NORTH)`
- **method** `return selectRotation(angle, FACING_NORTH, FACING_EAST, FACING_SOUTH, FACING_WEST)`
- **method** `return selectRotation(angle, FACING_SOUTH, FACING_WEST, FACING_NORTH, FACING_EAST)`
- **method** `return selectRotation(angle, NONE, X_90, X_180, X_270)`
- **method** `return selectRotation(angle, NONE, Y_90, Y_180, Y_270)`
- **method** `return selectRotation(angle, NONE, Z_90, Z_180, Z_270)`
- **method** `Transform selectRotation(Rotation angle, Transform rotate0, Transform rotate90, Transform rotate180, Transform rotate270)`  
  _static_
- **ctor** `then(Y_180)`
- **ctor** `then(Y_180)`
- **ctor** `this(axis, 90)`
- **method** `String toString()`  
  _public_

