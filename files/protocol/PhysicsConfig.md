# protocol/PhysicsConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/PhysicsConfig.java`

## Types

### class `PhysicsConfig`

```java
public class PhysicsConfig
```

#### Fields

- `boolean allowRolling`  
  _public_
- `int bounceCount`  
  _public_
- `double bounceLimit`  
  _public_
- `double bounciness`  
  _public_
- `boolean computePitch`  
  _public_
- `boolean computeYaw`  
  _public_
- `PhysicsConfig copy`
- `return copy`
- `double density`  
  _public_
- `double densityAir`  
  _public_
- `double densityWater`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `double gravity`  
  _public_
- `double hitWaterImpulseLoss`  
  _public_
- `int MAX_SIZE`  
  _final_
- `double moveOutOfSolidSpeed`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `PhysicsConfig obj`
- `return obj`
- `PhysicsConfig other`
- `double rollingFrictionFactor`  
  _public_
- `float rollingSpeed`  
  _public_
- `double rotationForce`  
  _public_
- `RotationMode rotationMode`  
  _public_
- `float speedRotationFactor`  
  _public_
- `boolean sticksVertically`  
  _public_
- `double swimmingDampingFactor`  
  _public_
- `double terminalVelocityAir`  
  _public_
- `double terminalVelocityWater`  
  _public_
- `return true`
- `PhysicsType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `PhysicsConfig clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `PhysicsConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 122 bytes")`
- **ctor** `getDoubleLE(offset + 1)`
- **ctor** `getDoubleLE(offset + 9)`
- **ctor** `getDoubleLE(offset + 17)`
- **ctor** `getDoubleLE(offset + 29)`
- **ctor** `getDoubleLE(offset + 41)`
- **ctor** `getDoubleLE(offset + 49)`
- **ctor** `getDoubleLE(offset + 57)`
- **ctor** `getDoubleLE(offset + 65)`
- **ctor** `getDoubleLE(offset + 73)`
- **ctor** `getDoubleLE(offset + 81)`
- **ctor** `getDoubleLE(offset + 89)`
- **ctor** `getDoubleLE(offset + 101)`
- **ctor** `getDoubleLE(offset + 110)`
- **ctor** `getFloatLE(offset + 97)`
- **ctor** `getFloatLE(offset + 118)`
- **ctor** `getIntLE(offset + 25)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof PhysicsConfig)`
- **method** `public PhysicsConfig(@Nonnull PhysicsType type, double density, double gravity, double bounciness, int bounceCount, double bounceLimit, boolean sticksVertically, boolean computeYaw, boolean computePitch, @Nonnull RotationMode rotationMode, double moveOutOfSolidSpeed, double terminalVelocityAir, double densityAir, double terminalVelocityWater, double densityWater, double hitWaterImpulseLoss, double rotationForce, float speedRotationFactor, double swimmingDampingFactor, boolean allowRolling, double rollingFrictionFactor, float rollingSpeed)`
- **method** `public PhysicsConfig(@Nonnull PhysicsConfig other)`
- **method** `new PhysicsConfig()`
- **method** `new PhysicsConfig()`
- **method** `public PhysicsConfig()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.sticksVertically ? 1 : 0)`
- **ctor** `writeByte(this.computeYaw ? 1 : 0)`
- **ctor** `writeByte(this.computePitch ? 1 : 0)`
- **ctor** `writeByte(this.allowRolling ? 1 : 0)`
- **ctor** `writeDoubleLE(this.density)`
- **ctor** `writeDoubleLE(this.gravity)`
- **ctor** `writeDoubleLE(this.bounciness)`
- **ctor** `writeDoubleLE(this.bounceLimit)`
- **ctor** `writeDoubleLE(this.moveOutOfSolidSpeed)`
- **ctor** `writeDoubleLE(this.terminalVelocityAir)`
- **ctor** `writeDoubleLE(this.densityAir)`
- **ctor** `writeDoubleLE(this.terminalVelocityWater)`
- **ctor** `writeDoubleLE(this.densityWater)`
- **ctor** `writeDoubleLE(this.hitWaterImpulseLoss)`
- **ctor** `writeDoubleLE(this.rotationForce)`
- **ctor** `writeDoubleLE(this.swimmingDampingFactor)`
- **ctor** `writeDoubleLE(this.rollingFrictionFactor)`
- **ctor** `writeFloatLE(this.speedRotationFactor)`
- **ctor** `writeFloatLE(this.rollingSpeed)`
- **ctor** `writeIntLE(this.bounceCount)`

