# builtin/hytalegenerator/density/nodes/PlaneDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/PlaneDensity.java`

## Types

### class `PlaneDensity`

```java
public class PlaneDensity extends Density
```

#### Fields

- `double distance`
- `double distance`
- `Double2DoubleFunction distanceCurve`  
  _final_
- `boolean isAnchored`  
  _final_
- `boolean isPlaneHorizontal`  
  _final_
- `Vector3d nearestPoint`
- `Vector3d p0`
- `Vector3d planeNormal`  
  _final_
- `Vector3d pos`
- `Vector3d position`
- `Vector3d vectorFromPlane`
- `double ZERO_DELTA`  
  _final_
- `Vector3d ZERO_VECTOR`  
  _final_

#### Methods / Constructors

- **ctor** `abs(p0.y - position.y)`
- **ctor** `addScaled(p0, -1.0D)`
- **ctor** `get(distance)`
- **ctor** `get(distance)`
- **ctor** `if(this.isAnchored)`
- **ctor** `if(this.isPlaneHorizontal)`
- **ctor** `if(context == null)`
- **ctor** `if(p0 == null)`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `nearestPointOnLine3d(context.position, ZERO_VECTOR, this.planeNormal)`
- **ctor** `nearestPointOnLine3d(pos, ZERO_VECTOR, this.planeNormal)`
- **method** `public PlaneDensity(@Nonnull Double2DoubleFunction distanceCurve, @Nonnull Vector3d planeNormal, boolean isAnchored)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **method** `return processAnchored(context.position.x, context.position.y, context.position.z, context)`
- **method** `double processAnchored(double x, double y, double z, @Nullable Density.Context context)`  
  _private_
- **method** `new Vector3d()`
- **method** `new Vector3d(x, y, z)`

