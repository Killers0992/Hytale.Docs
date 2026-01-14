# protocol/BlockMovementSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockMovementSettings.java`

## Types

### class `BlockMovementSettings`

```java
public class BlockMovementSettings
```

#### Fields

- `float acceleration`  
  _public_
- `float bounceVelocity`  
  _public_
- `float climbDownSpeedMultiplier`  
  _public_
- `float climbLateralSpeedMultiplier`  
  _public_
- `float climbUpSpeedMultiplier`  
  _public_
- `BlockMovementSettings copy`
- `return copy`
- `float drag`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float friction`  
  _public_
- `float horizontalSpeedMultiplier`  
  _public_
- `boolean isBouncy`  
  _public_
- `boolean isClimbable`  
  _public_
- `float jumpForceMultiplier`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BlockMovementSettings obj`
- `return obj`
- `BlockMovementSettings other`
- `float terminalVelocityModifier`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BlockMovementSettings()`
- **method** `public BlockMovementSettings(boolean isClimbable, float climbUpSpeedMultiplier, float climbDownSpeedMultiplier, float climbLateralSpeedMultiplier, boolean isBouncy, float bounceVelocity, float drag, float friction, float terminalVelocityModifier, float horizontalSpeedMultiplier, float acceleration, float jumpForceMultiplier)`
- **method** `public BlockMovementSettings(@Nonnull BlockMovementSettings other)`
- **method** `new BlockMovementSettings()`
- **method** `new BlockMovementSettings()`
- **method** `BlockMovementSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockMovementSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 42 bytes")`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 9)`
- **ctor** `getFloatLE(offset + 14)`
- **ctor** `getFloatLE(offset + 18)`
- **ctor** `getFloatLE(offset + 22)`
- **ctor** `getFloatLE(offset + 26)`
- **ctor** `getFloatLE(offset + 30)`
- **ctor** `getFloatLE(offset + 34)`
- **ctor** `getFloatLE(offset + 38)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BlockMovementSettings)`
- **ctor** `return(this.isClimbable == other.isClimbable && this.climbUpSpeedMultiplier == other.climbUpSpeedMultiplier && this.climbDownSpeedMultiplier == other.climbDownSpeedMultiplier && this.climbLateralSpeedMultiplier == other.climbLateralSpeedMultiplier && this.isBouncy == other.isBouncy && this.bounceVelocity == other.bounceVelocity && this.drag == other.drag && this.friction == other.friction && this.terminalVelocityModifier == other.terminalVelocityModifier && this.horizontalSpeedMultiplier == other.horizontalSpeedMultiplier && this.acceleration == other.acceleration && this.jumpForceMultiplier == other.jumpForceMultiplier)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.isClimbable ? 1 : 0)`
- **ctor** `writeByte(this.isBouncy ? 1 : 0)`
- **ctor** `writeFloatLE(this.climbUpSpeedMultiplier)`
- **ctor** `writeFloatLE(this.climbDownSpeedMultiplier)`
- **ctor** `writeFloatLE(this.climbLateralSpeedMultiplier)`
- **ctor** `writeFloatLE(this.bounceVelocity)`
- **ctor** `writeFloatLE(this.drag)`
- **ctor** `writeFloatLE(this.friction)`
- **ctor** `writeFloatLE(this.terminalVelocityModifier)`
- **ctor** `writeFloatLE(this.horizontalSpeedMultiplier)`
- **ctor** `writeFloatLE(this.acceleration)`
- **ctor** `writeFloatLE(this.jumpForceMultiplier)`

