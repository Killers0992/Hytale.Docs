# server/npc/util/AimingData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/AimingData.java`

## Types

### class `AimingData`

```java
public class AimingData implements ExtraInfoProvider /* */
```

#### Fields

- `double ANGLE_EPSILON`  
  _final_
- `BallisticData ballisticData`  
  _private_
- `double c1`
- `double c2`
- `double c3`
- `double c4`
- `double chargeDistance`  
  _private_
- `double d2`
- `double depthOffset`  
  _private_
- `double desiredHitAngle`  
  _private_
- `double differencePitch`
- `double differenceYaw`
- `return false`
- `double gravity`
- `float h`
- `boolean haveAttacked`  
  _private_
- `boolean haveOrientation`  
  _private_
- `boolean haveSolution`  
  _private_
- `int i`
- `double lastT`
- `double len`
- `double MIN_AIMING_DISTANCE`  
  _final_
- `double MIN_AIMING_DISTANCE_2`  
  _final_
- `double MIN_AIR_TIME`  
  _final_
- `double MIN_MOVE_SPEED_STATIC`  
  _final_
- `double MIN_MOVE_SPEED_STATIC_2`  
  _final_
- `double muzzleVelocity`
- `double newLen`
- `return null`
- `return null`
- `int numResults`
- `int numSolutions`
- `< numSolutions`
- `int owner`  
  _private_
- `float p`
- `float[] pitch`  
  _final_
- `boolean pitchAdjustOffset`  
  _private_
- `double scale`
- `double sine`
- `double[] solutions`
- `double t`
- `Ref<EntityStore> target`  
  _private_
- `double tx`
- `double tz`
- `boolean useFlatTrajectory`  
  _private_
- `double v2`
- `double xxzz`
- `float[] yaw`  
  _final_

#### Methods / Constructors

- **ctor** `asin(sine)`
- **ctor** `clear()`
- **method** `void clear()`  
  _public_
- **method** `void clearSolution()`  
  _public_
- **ctor** `clearSolution()`
- **method** `boolean computeSolution(double x, double y, double z, double vx, double vy, double vz)`  
  _public_
- **method** `boolean computeStaticSolution(double dx, double dy)`  
  _protected_
- **ctor** `dotProduct(vx, vy, vz)`
- **ctor** `for(int i = 0; i < numSolutions; i++)`
- **method** `BallisticData getBallisticData()`  
  _public_
- **method** `double getChargeDistance()`  
  _public_
- **method** `double getDesiredHitAngle()`  
  _public_
- **ctor** `getGravity()`
- **ctor** `getMuzzleVelocity()`
- **method** `float getPitch()`  
  _public_
- **method** `return getPitch(this.useFlatTrajectory)`
- **method** `float getPitch(boolean flatTrajectory)`  
  _public_
- **method** `Ref<EntityStore> getTarget()`  
  _public_
- **method** `Class<AimingData> getType()`  
  _public_
- **method** `float getYaw()`  
  _public_
- **method** `return getYaw(this.useFlatTrajectory)`
- **method** `float getYaw(boolean flatTrajectory)`  
  _public_
- **method** `boolean haveOrientation()`  
  _public_
- **ctor** `headingFromDirection(tx, tz)`
- **ctor** `if(!this.pitchAdjustOffset && xxzz > this.depthOffset * this.depthOffset)`
- **ctor** `if(v2 < 1.0E-4D)`
- **ctor** `if(numSolutions == 0)`
- **ctor** `if(t > 0.01D)`
- **ctor** `if(numResults == 0 || t > lastT)`
- **ctor** `if(numResults == 0)`
- **ctor** `if(numResults == 1)`
- **method** `boolean isBallistic()`  
  _public_
- **method** `boolean isClaimedBy(int id)`  
  _public_
- **method** `boolean isHaveAttacked()`  
  _public_
- **method** `boolean isOnTarget(float yaw, float pitch, double hitAngle)`  
  _public_
- **ctor** `pitchFromDirection(x, y, z)`
- **ctor** `pitchFromDirection(x, y, z)`
- **method** `void release()`  
  _public_
- **method** `void requireBallistic(@Nonnull BallisticData ballisticData)`  
  _public_
- **method** `void requireCloseCombat()`  
  _public_
- **ctor** `return(this.ballisticData != null)`
- **ctor** `return(this.haveOrientation || this.haveSolution)`
- **ctor** `return(-hitAngle <= differenceYaw && differenceYaw <= hitAngle)`
- **ctor** `return(differencePitch >= -0.1D && differencePitch <= 0.1D && differenceYaw >= -0.1D && differenceYaw <= 0.1D)`
- **ctor** `return(this.owner == id)`
- **method** `void setChargeDistance(double chargeDistance)`  
  _public_
- **method** `void setDepthOffset(double depthOffset, boolean pitchAdjustOffset)`  
  _public_
- **method** `void setDesiredHitAngle(double desiredHitAngle)`  
  _public_
- **method** `void setHaveAttacked(boolean haveAttacked)`  
  _public_
- **method** `void setOrientation(float yaw, float pitch)`  
  _public_
- **method** `void setTarget(Ref<EntityStore> ref)`  
  _public_
- **method** `void setUseFlatTrajectory(boolean useFlatTrajectory)`  
  _public_
- **ctor** `solveQuartic(c4, c3, c2, c1, d2, solutions)`
- **ctor** `sqrt(xxzz)`
- **method** `void tryClaim(int id)`  
  _public_

