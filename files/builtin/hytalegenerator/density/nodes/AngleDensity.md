# builtin/hytalegenerator/density/nodes/AngleDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/AngleDensity.java`

## Types

### class `AngleDensity`

```java
public class AngleDensity extends Density /* */
```

#### Fields

- `double HALF_PI`  
  _final_
- `Vector3d otherVector`
- `double slopeAngle`
- `return slopeAngle`
- `boolean toAxis`  
  _final_
- `Vector3d vector`  
  _final_
- `VectorProvider vectorProvider`  
  _private_

#### Methods / Constructors

- **ctor** `angle(this.vector, otherVector)`
- **method** `public AngleDensity(@Nonnull VectorProvider vectorProvider, @Nonnull Vector3d vector, boolean toAxis)`
- **ctor** `clone()`
- **ctor** `if(this.toAxis && slopeAngle > 1.5707963267948966D)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_

