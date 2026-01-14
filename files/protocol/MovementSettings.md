# protocol/MovementSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/MovementSettings.java`

## Types

### class `MovementSettings`

```java
public class MovementSettings
```

#### Fields

- `float acceleration`  
  _public_
- `float airControlMaxMultiplier`  
  _public_
- `float airControlMaxSpeed`  
  _public_
- `float airControlMinMultiplier`  
  _public_
- `float airControlMinSpeed`  
  _public_
- `float airDragMax`  
  _public_
- `float airDragMaxSpeed`  
  _public_
- `float airDragMin`  
  _public_
- `float airDragMinSpeed`  
  _public_
- `float airFrictionMax`  
  _public_
- `float airFrictionMaxSpeed`  
  _public_
- `float airFrictionMin`  
  _public_
- `float airFrictionMinSpeed`  
  _public_
- `float airSpeedMultiplier`  
  _public_
- `boolean autoJumpDisableJumping`  
  _public_
- `float autoJumpObstacleEffectDuration`  
  _public_
- `float autoJumpObstacleMaxAngle`  
  _public_
- `float autoJumpObstacleSpeedLoss`  
  _public_
- `float autoJumpObstacleSprintEffectDuration`  
  _public_
- `float autoJumpObstacleSprintSpeedLoss`  
  _public_
- `float backwardCrouchSpeedMultiplier`  
  _public_
- `float backwardRunSpeedMultiplier`  
  _public_
- `float backwardWalkSpeedMultiplier`  
  _public_
- `float baseSpeed`  
  _public_
- `boolean canFly`  
  _public_
- `float climbDownSprintSpeed`  
  _public_
- `float climbSpeed`  
  _public_
- `float climbSpeedLateral`  
  _public_
- `float climbUpSprintSpeed`  
  _public_
- `float collisionExpulsionForce`  
  _public_
- `float comboAirSpeedMultiplier`  
  _public_
- `MovementSettings copy`
- `return copy`
- `float dragCoefficient`  
  _public_
- `float fallEffectDuration`  
  _public_
- `float fallJumpForce`  
  _public_
- `float fallMomentumLoss`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float forwardCrouchSpeedMultiplier`  
  _public_
- `float forwardRunSpeedMultiplier`  
  _public_
- `float forwardSprintSpeedMultiplier`  
  _public_
- `float forwardWalkSpeedMultiplier`  
  _public_
- `float horizontalFlySpeed`  
  _public_
- `boolean invertedGravity`  
  _public_
- `float jumpBufferDuration`  
  _public_
- `float jumpBufferMaxYVelocity`  
  _public_
- `float jumpForce`  
  _public_
- `float mass`  
  _public_
- `int MAX_SIZE`  
  _final_
- `float maxFallSpeedToEngageRoll`  
  _public_
- `float maxSpeedMultiplier`  
  _public_
- `float minFallSpeedToEngageRoll`  
  _public_
- `float minSlideEntrySpeed`  
  _public_
- `float minSpeedMultiplier`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `MovementSettings obj`
- `return obj`
- `MovementSettings other`
- `float rollExitSpeedModifier`  
  _public_
- `float rollStartSpeedModifier`  
  _public_
- `float rollTimeToComplete`  
  _public_
- `float slideExitSpeed`  
  _public_
- `float strafeCrouchSpeedMultiplier`  
  _public_
- `float strafeRunSpeedMultiplier`  
  _public_
- `float strafeWalkSpeedMultiplier`  
  _public_
- `float swimJumpForce`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float variableJumpFallForce`  
  _public_
- `float velocityResistance`  
  _public_
- `float verticalFlySpeed`  
  _public_
- `float wishDirectionGravityX`  
  _public_
- `float wishDirectionGravityY`  
  _public_
- `float wishDirectionWeightX`  
  _public_
- `float wishDirectionWeightY`  
  _public_

#### Methods / Constructors

- **method** `MovementSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `MovementSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 251 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 9)`
- **ctor** `getFloatLE(offset + 13)`
- **ctor** `getFloatLE(offset + 17)`
- **ctor** `getFloatLE(offset + 21)`
- **ctor** `getFloatLE(offset + 25)`
- **ctor** `getFloatLE(offset + 29)`
- **ctor** `getFloatLE(offset + 33)`
- **ctor** `getFloatLE(offset + 37)`
- **ctor** `getFloatLE(offset + 41)`
- **ctor** `getFloatLE(offset + 45)`
- **ctor** `getFloatLE(offset + 49)`
- **ctor** `getFloatLE(offset + 53)`
- **ctor** `getFloatLE(offset + 57)`
- **ctor** `getFloatLE(offset + 61)`
- **ctor** `getFloatLE(offset + 65)`
- **ctor** `getFloatLE(offset + 69)`
- **ctor** `getFloatLE(offset + 73)`
- **ctor** `getFloatLE(offset + 77)`
- **ctor** `getFloatLE(offset + 81)`
- **ctor** `getFloatLE(offset + 85)`
- **ctor** `getFloatLE(offset + 89)`
- **ctor** `getFloatLE(offset + 93)`
- **ctor** `getFloatLE(offset + 97)`
- **ctor** `getFloatLE(offset + 101)`
- **ctor** `getFloatLE(offset + 105)`
- **ctor** `getFloatLE(offset + 109)`
- **ctor** `getFloatLE(offset + 113)`
- **ctor** `getFloatLE(offset + 117)`
- **ctor** `getFloatLE(offset + 121)`
- **ctor** `getFloatLE(offset + 125)`
- **ctor** `getFloatLE(offset + 129)`
- **ctor** `getFloatLE(offset + 133)`
- **ctor** `getFloatLE(offset + 137)`
- **ctor** `getFloatLE(offset + 142)`
- **ctor** `getFloatLE(offset + 146)`
- **ctor** `getFloatLE(offset + 150)`
- **ctor** `getFloatLE(offset + 154)`
- **ctor** `getFloatLE(offset + 158)`
- **ctor** `getFloatLE(offset + 162)`
- **ctor** `getFloatLE(offset + 166)`
- **ctor** `getFloatLE(offset + 170)`
- **ctor** `getFloatLE(offset + 174)`
- **ctor** `getFloatLE(offset + 178)`
- **ctor** `getFloatLE(offset + 182)`
- **ctor** `getFloatLE(offset + 186)`
- **ctor** `getFloatLE(offset + 190)`
- **ctor** `getFloatLE(offset + 194)`
- **ctor** `getFloatLE(offset + 198)`
- **ctor** `getFloatLE(offset + 202)`
- **ctor** `getFloatLE(offset + 206)`
- **ctor** `getFloatLE(offset + 210)`
- **ctor** `getFloatLE(offset + 214)`
- **ctor** `getFloatLE(offset + 218)`
- **ctor** `getFloatLE(offset + 223)`
- **ctor** `getFloatLE(offset + 227)`
- **ctor** `getFloatLE(offset + 231)`
- **ctor** `getFloatLE(offset + 235)`
- **ctor** `getFloatLE(offset + 239)`
- **ctor** `getFloatLE(offset + 243)`
- **ctor** `getFloatLE(offset + 247)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof MovementSettings)`
- **method** `public MovementSettings()`
- **method** `public MovementSettings(float mass, float dragCoefficient, boolean invertedGravity, float velocityResistance, float jumpForce, float swimJumpForce, float jumpBufferDuration, float jumpBufferMaxYVelocity, float acceleration, float airDragMin, float airDragMax, float airDragMinSpeed, float airDragMaxSpeed, float airFrictionMin, float airFrictionMax, float airFrictionMinSpeed, float airFrictionMaxSpeed, float airSpeedMultiplier, float airControlMinSpeed, float airControlMaxSpeed, float airControlMinMultiplier, float airControlMaxMultiplier, float comboAirSpeedMultiplier, float baseSpeed, float climbSpeed, float climbSpeedLateral, float climbUpSprintSpeed, float climbDownSprintSpeed, float horizontalFlySpeed, float verticalFlySpeed, float maxSpeedMultiplier, float minSpeedMultiplier, float wishDirectionGravityX, float wishDirectionGravityY, float wishDirectionWeightX, float wishDirectionWeightY, boolean canFly, float collisionExpulsionForce, float forwardWalkSpeedMultiplier, float backwardWalkSpeedMultiplier, float strafeWalkSpeedMultiplier, float forwardRunSpeedMultiplier, float backwardRunSpeedMultiplier, float strafeRunSpeedMultiplier, float forwardCrouchSpeedMultiplier, float backwardCrouchSpeedMultiplier, float strafeCrouchSpeedMultiplier, float forwardSprintSpeedMultiplier, float variableJumpFallForce, float fallEffectDuration, float fallJumpForce, float fallMomentumLoss, float autoJumpObstacleSpeedLoss, float autoJumpObstacleSprintSpeedLoss, float autoJumpObstacleEffectDuration, float autoJumpObstacleSprintEffectDuration, float autoJumpObstacleMaxAngle, boolean autoJumpDisableJumping, float minSlideEntrySpeed, float slideExitSpeed, float minFallSpeedToEngageRoll, float maxFallSpeedToEngageRoll, float rollStartSpeedModifier, float rollExitSpeedModifier, float rollTimeToComplete)`
- **method** `public MovementSettings(@Nonnull MovementSettings other)`
- **method** `new MovementSettings()`
- **method** `new MovementSettings()`
- **ctor** `return(this.mass == other.mass && this.dragCoefficient == other.dragCoefficient && this.invertedGravity == other.invertedGravity && this.velocityResistance == other.velocityResistance && this.jumpForce == other.jumpForce && this.swimJumpForce == other.swimJumpForce && this.jumpBufferDuration == other.jumpBufferDuration && this.jumpBufferMaxYVelocity == other.jumpBufferMaxYVelocity && this.acceleration == other.acceleration && this.airDragMin == other.airDragMin && this.airDragMax == other.airDragMax && this.airDragMinSpeed == other.airDragMinSpeed && this.airDragMaxSpeed == other.airDragMaxSpeed && this.airFrictionMin == other.airFrictionMin && this.airFrictionMax == other.airFrictionMax && this.airFrictionMinSpeed == other.airFrictionMinSpeed && this.airFrictionMaxSpeed == other.airFrictionMaxSpeed && this.airSpeedMultiplier == other.airSpeedMultiplier && this.airControlMinSpeed == other.airControlMinSpeed && this.airControlMaxSpeed == other.airControlMaxSpeed && this.airControlMinMultiplier == other.airControlMinMultiplier && this.airControlMaxMultiplier == other.airControlMaxMultiplier && this.comboAirSpeedMultiplier == other.comboAirSpeedMultiplier && this.baseSpeed == other.baseSpeed && this.climbSpeed == other.climbSpeed && this.climbSpeedLateral == other.climbSpeedLateral && this.climbUpSprintSpeed == other.climbUpSprintSpeed && this.climbDownSprintSpeed == other.climbDownSprintSpeed && this.horizontalFlySpeed == other.horizontalFlySpeed && this.verticalFlySpeed == other.verticalFlySpeed && this.maxSpeedMultiplier == other.maxSpeedMultiplier && this.minSpeedMultiplier == other.minSpeedMultiplier && this.wishDirectionGravityX == other.wishDirectionGravityX && this.wishDirectionGravityY == other.wishDirectionGravityY && this.wishDirectionWeightX == other.wishDirectionWeightX && this.wishDirectionWeightY == other.wishDirectionWeightY && this.canFly == other.canFly && this.collisionExpulsionForce == other.collisionExpulsionForce && this.forwardWalkSpeedMultiplier == other.forwardWalkSpeedMultiplier && this.backwardWalkSpeedMultiplier == other.backwardWalkSpeedMultiplier && this.strafeWalkSpeedMultiplier == other.strafeWalkSpeedMultiplier && this.forwardRunSpeedMultiplier == other.forwardRunSpeedMultiplier && this.backwardRunSpeedMultiplier == other.backwardRunSpeedMultiplier && this.strafeRunSpeedMultiplier == other.strafeRunSpeedMultiplier && this.forwardCrouchSpeedMultiplier == other.forwardCrouchSpeedMultiplier && this.backwardCrouchSpeedMultiplier == other.backwardCrouchSpeedMultiplier && this.strafeCrouchSpeedMultiplier == other.strafeCrouchSpeedMultiplier && this.forwardSprintSpeedMultiplier == other.forwardSprintSpeedMultiplier && this.variableJumpFallForce == other.variableJumpFallForce && this.fallEffectDuration == other.fallEffectDuration && this.fallJumpForce == other.fallJumpForce && this.fallMomentumLoss == other.fallMomentumLoss && this.autoJumpObstacleSpeedLoss == other.autoJumpObstacleSpeedLoss && this.autoJumpObstacleSprintSpeedLoss == other.autoJumpObstacleSprintSpeedLoss && this.autoJumpObstacleEffectDuration == other.autoJumpObstacleEffectDuration && this.autoJumpObstacleSprintEffectDuration == other.autoJumpObstacleSprintEffectDuration && this.autoJumpObstacleMaxAngle == other.autoJumpObstacleMaxAngle && this.autoJumpDisableJumping == other.autoJumpDisableJumping && this.minSlideEntrySpeed == other.minSlideEntrySpeed && this.slideExitSpeed == other.slideExitSpeed && this.minFallSpeedToEngageRoll == other.minFallSpeedToEngageRoll && this.maxFallSpeedToEngageRoll == other.maxFallSpeedToEngageRoll && this.rollStartSpeedModifier == other.rollStartSpeedModifier && this.rollExitSpeedModifier == other.rollExitSpeedModifier && this.rollTimeToComplete == other.rollTimeToComplete)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.invertedGravity ? 1 : 0)`
- **ctor** `writeByte(this.canFly ? 1 : 0)`
- **ctor** `writeByte(this.autoJumpDisableJumping ? 1 : 0)`
- **ctor** `writeFloatLE(this.mass)`
- **ctor** `writeFloatLE(this.dragCoefficient)`
- **ctor** `writeFloatLE(this.velocityResistance)`
- **ctor** `writeFloatLE(this.jumpForce)`
- **ctor** `writeFloatLE(this.swimJumpForce)`
- **ctor** `writeFloatLE(this.jumpBufferDuration)`
- **ctor** `writeFloatLE(this.jumpBufferMaxYVelocity)`
- **ctor** `writeFloatLE(this.acceleration)`
- **ctor** `writeFloatLE(this.airDragMin)`
- **ctor** `writeFloatLE(this.airDragMax)`
- **ctor** `writeFloatLE(this.airDragMinSpeed)`
- **ctor** `writeFloatLE(this.airDragMaxSpeed)`
- **ctor** `writeFloatLE(this.airFrictionMin)`
- **ctor** `writeFloatLE(this.airFrictionMax)`
- **ctor** `writeFloatLE(this.airFrictionMinSpeed)`
- **ctor** `writeFloatLE(this.airFrictionMaxSpeed)`
- **ctor** `writeFloatLE(this.airSpeedMultiplier)`
- **ctor** `writeFloatLE(this.airControlMinSpeed)`
- **ctor** `writeFloatLE(this.airControlMaxSpeed)`
- **ctor** `writeFloatLE(this.airControlMinMultiplier)`
- **ctor** `writeFloatLE(this.airControlMaxMultiplier)`
- **ctor** `writeFloatLE(this.comboAirSpeedMultiplier)`
- **ctor** `writeFloatLE(this.baseSpeed)`
- **ctor** `writeFloatLE(this.climbSpeed)`
- **ctor** `writeFloatLE(this.climbSpeedLateral)`
- **ctor** `writeFloatLE(this.climbUpSprintSpeed)`
- **ctor** `writeFloatLE(this.climbDownSprintSpeed)`
- **ctor** `writeFloatLE(this.horizontalFlySpeed)`
- **ctor** `writeFloatLE(this.verticalFlySpeed)`
- **ctor** `writeFloatLE(this.maxSpeedMultiplier)`
- **ctor** `writeFloatLE(this.minSpeedMultiplier)`
- **ctor** `writeFloatLE(this.wishDirectionGravityX)`
- **ctor** `writeFloatLE(this.wishDirectionGravityY)`
- **ctor** `writeFloatLE(this.wishDirectionWeightX)`
- **ctor** `writeFloatLE(this.wishDirectionWeightY)`
- **ctor** `writeFloatLE(this.collisionExpulsionForce)`
- **ctor** `writeFloatLE(this.forwardWalkSpeedMultiplier)`
- **ctor** `writeFloatLE(this.backwardWalkSpeedMultiplier)`
- **ctor** `writeFloatLE(this.strafeWalkSpeedMultiplier)`
- **ctor** `writeFloatLE(this.forwardRunSpeedMultiplier)`
- **ctor** `writeFloatLE(this.backwardRunSpeedMultiplier)`
- **ctor** `writeFloatLE(this.strafeRunSpeedMultiplier)`
- **ctor** `writeFloatLE(this.forwardCrouchSpeedMultiplier)`
- **ctor** `writeFloatLE(this.backwardCrouchSpeedMultiplier)`
- **ctor** `writeFloatLE(this.strafeCrouchSpeedMultiplier)`
- **ctor** `writeFloatLE(this.forwardSprintSpeedMultiplier)`
- **ctor** `writeFloatLE(this.variableJumpFallForce)`
- **ctor** `writeFloatLE(this.fallEffectDuration)`
- **ctor** `writeFloatLE(this.fallJumpForce)`
- **ctor** `writeFloatLE(this.fallMomentumLoss)`
- **ctor** `writeFloatLE(this.autoJumpObstacleSpeedLoss)`
- **ctor** `writeFloatLE(this.autoJumpObstacleSprintSpeedLoss)`
- **ctor** `writeFloatLE(this.autoJumpObstacleEffectDuration)`
- **ctor** `writeFloatLE(this.autoJumpObstacleSprintEffectDuration)`
- **ctor** `writeFloatLE(this.autoJumpObstacleMaxAngle)`
- **ctor** `writeFloatLE(this.minSlideEntrySpeed)`
- **ctor** `writeFloatLE(this.slideExitSpeed)`
- **ctor** `writeFloatLE(this.minFallSpeedToEngageRoll)`
- **ctor** `writeFloatLE(this.maxFallSpeedToEngageRoll)`
- **ctor** `writeFloatLE(this.rollStartSpeedModifier)`
- **ctor** `writeFloatLE(this.rollExitSpeedModifier)`
- **ctor** `writeFloatLE(this.rollTimeToComplete)`

