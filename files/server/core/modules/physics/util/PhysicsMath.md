# server/core/modules/physics/util/PhysicsMath.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/util/PhysicsMath.java`

## Types

### class `PhysicsMath`

```java
public class PhysicsMath
```

#### Fields

- `double AIR_DENSITY`  
  _final_
- `double area`
- `return area`
- `double areaMetersSquared`
- `double DENSITY_AIR`  
  _final_
- `double DENSITY_WATER`  
  _final_
- `float HEADING_DIRECTION`  
  _final_
- `double left`
- `double massGrams`
- `return outDirection`
- `return rad`
- `return rad`
- `double ratio`
- `double right`
- `float sx`

#### Methods / Constructors

- **ctor** `abs(speed / terminalSpeed)`
- **ctor** `atan2(-x, -z)`
- **method** `double computeDragCoefficient(double terminalSpeed, double area, double mass, double gravity)`  
  _static_
- **method** `double computeProjectedArea(double x, double y, double z, @Nonnull Box box)`  
  _static_
- **method** `double computeProjectedArea(@Nonnull Vector3d direction, @Nonnull Box box)`  
  _static_
- **method** `return computeProjectedArea(direction.x, direction.y, direction.z, box)`
- **method** `double computeTerminalSpeed(double dragCoefficient, double area, double mass, double gravity)`  
  _static_
- **ctor** `cos(pitch)`
- **ctor** `cos(1.0F * heading)`
- **method** `double getAcceleration(double speed, double terminalSpeed)`  
  _static_
- **method** `double getRelativeDensity(Vector3d position, Box boundingBox)`  
  _static_
- **method** `double getTerminalVelocity(double mass, double density, double areaMillimetersSquared, double dragCoefficient)`  
  _static_
- **method** `float headingFromDirection(double x, double z)`  
  _static_
- **method** `float headingX(float heading)`  
  _static_
- **method** `float headingZ(float heading)`  
  _static_
- **ctor** `height()`
- **ctor** `height()`
- **ctor** `if(x != 0.0D)`
- **ctor** `if(y != 0.0D)`
- **ctor** `if(z != 0.0D)`
- **ctor** `if(rad < 0.0F)`
- **ctor** `if(rad >= 3.1415927F)`
- **ctor** `lengthOfIntersection(a.min.z, a.max.z, posBZ + b.min.z, posBZ + b.max.z)`
- **method** `double lengthOfIntersection(double aMin, double aMax, double bMin, double bMax)`  
  _static_
- **ctor** `max(aMin, bMin)`
- **ctor** `max(0.0D, right - left)`
- **ctor** `min(aMax, bMax)`
- **method** `float normalizeAngle(float rad)`  
  _static_
- **ctor** `normalizeAngle(rad)`
- **method** `float normalizeTurnAngle(float rad)`  
  _static_
- **method** `float pitchFromDirection(double x, double y, double z)`  
  _static_
- **ctor** `pitchX(pitch)`
- **method** `float pitchX(float pitch)`  
  _static_
- **ctor** `pitchY(pitch)`
- **method** `float pitchY(float pitch)`  
  _static_
- **ctor** `sin(pitch)`
- **ctor** `sin(1.0F * heading)`
- **ctor** `sqrt(64.0D * massGrams / density * areaMetersSquared * dragCoefficient)`
- **ctor** `sqrt(mass * gravity / area * dragCoefficient)`
- **method** `Vector3d vectorFromAngles(float heading, float pitch, @Nonnull Vector3d outDirection)`  
  _static_
- **method** `double volumeOfIntersection(@Nonnull Box a, @Nonnull Vector3d posA, @Nonnull Box b, @Nonnull Vector3d posB)`  
  _static_
- **method** `return volumeOfIntersection(a, posA, b, posB.x, posB.y, posB.z)`
- **method** `double volumeOfIntersection(@Nonnull Box a, @Nonnull Vector3d posA, @Nonnull Box b, double posBX, double posBY, double posBZ)`  
  _static_
- **ctor** `width()`

