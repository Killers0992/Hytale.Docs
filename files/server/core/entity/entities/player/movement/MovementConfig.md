# server/core/entity/entities/player/movement/MovementConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/movement/MovementConfig.java`

## Types

### class `MovementConfig`

```java
public class MovementConfig implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, MovementConfig>>, NetworkSerializable<MovementSettings> /* */
```

#### Fields

- `float acceleration`  
  _protected_
- `float airControlMaxMultiplier`  
  _protected_
- `float airControlMaxSpeed`  
  _protected_
- `float airControlMinMultiplier`  
  _protected_
- `float airControlMinSpeed`  
  _protected_
- `float airDragMax`  
  _protected_
- `float airDragMaxSpeed`  
  _protected_
- `float airDragMin`  
  _protected_
- `float airDragMinSpeed`  
  _protected_
- `float airFrictionMax`  
  _protected_
- `float airFrictionMaxSpeed`  
  _protected_
- `float airFrictionMin`  
  _protected_
- `float airFrictionMinSpeed`  
  _protected_
- `float airSpeedMultiplier`  
  _protected_
- `MovementConfig>> ASSET_STORE`
- `return ASSET_STORE`
- `boolean autoJumpDisableJumping`  
  _protected_
- `float autoJumpObstacleEffectDuration`  
  _protected_
- `float autoJumpObstacleMaxAngle`  
  _protected_
- `float autoJumpObstacleSpeedLoss`  
  _protected_
- `float autoJumpObstacleSprintEffectDuration`  
  _protected_
- `float autoJumpObstacleSprintSpeedLoss`  
  _protected_
- `float backwardCrouchSpeedMultiplier`  
  _protected_
- `float backwardRunSpeedMultiplier`  
  _protected_
- `float backwardWalkSpeedMultiplier`  
  _protected_
- `float baseSpeed`  
  _protected_
- `float climbDownSprintSpeed`  
  _protected_
- `float climbSpeed`  
  _protected_
- `float climbSpeedLateral`  
  _protected_
- `float climbUpSprintSpeed`  
  _protected_
- `MovementConfig> CODEC`
- `float collisionExpulsionForce`  
  _protected_
- `float comboAirSpeedMultiplier`  
  _protected_
- `String DEFAULT_ID`  
  _final_
- `int DEFAULT_INDEX`  
  _final_
- `MovementConfig DEFAULT_MOVEMENT`  
  _final_
- `AssetExtraInfo.Data extraData`  
  _protected_
- `float fallDamagePartialMitigationPercent`  
  _protected_
- `float fallEffectDuration`  
  _protected_
- `float fallJumpForce`  
  _protected_
- `float fallMomentumLoss`  
  _protected_
- `float forwardCrouchSpeedMultiplier`  
  _protected_
- `float forwardRunSpeedMultiplier`  
  _protected_
- `float forwardSprintSpeedMultiplier`  
  _protected_
- `float forwardWalkSpeedMultiplier`  
  _protected_
- `float horizontalFlySpeed`  
  _protected_
- `String id`  
  _protected_
- `float jumpBufferDuration`  
  _protected_
- `float jumpBufferMaxYVelocity`  
  _protected_
- `float jumpForce`  
  _protected_
- `float maxFallSpeedRollFullMitigation`  
  _protected_
- `float maxFallSpeedToEngageRoll`  
  _protected_
- `float maxSpeedMultiplier`  
  _protected_
- `float minFallSpeedToEngageRoll`  
  _protected_
- `float minSlideEntrySpeed`  
  _protected_
- `float minSpeedMultiplier`  
  _protected_
- `MovementSettings packet`
- `return packet`
- `float rollExitSpeedModifier`  
  _protected_
- `float rollStartSpeedModifier`  
  _protected_
- `float rollTimeToComplete`  
  _protected_
- `float slideExitSpeed`  
  _protected_
- `float strafeCrouchSpeedMultiplier`  
  _protected_
- `float strafeRunSpeedMultiplier`  
  _protected_
- `float strafeWalkSpeedMultiplier`  
  _protected_
- `float swimJumpForce`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `float variableJumpFallForce`  
  _protected_
- `float velocityResistance`  
  _protected_
- `float verticalFlySpeed`  
  _protected_
- `float wishDirectionGravityX`  
  _protected_
- `float wishDirectionGravityY`  
  _protected_
- `float wishDirectionWeightX`  
  _protected_
- `float wishDirectionWeightY`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `float getAcceleration()`  
  _public_
- **method** `float getAirControlMaxMultiplier()`  
  _public_
- **method** `float getAirControlMaxSpeed()`  
  _public_
- **method** `float getAirControlMinMultiplier()`  
  _public_
- **method** `float getAirControlMinSpeed()`  
  _public_
- **method** `float getAirDragMax()`  
  _public_
- **method** `float getAirDragMaxSpeed()`  
  _public_
- **method** `float getAirDragMin()`  
  _public_
- **method** `float getAirDragMinSpeed()`  
  _public_
- **method** `float getAirFrictionMax()`  
  _public_
- **method** `float getAirFrictionMaxSpeed()`  
  _public_
- **method** `float getAirFrictionMin()`  
  _public_
- **method** `float getAirFrictionMinSpeed()`  
  _public_
- **method** `float getAirSpeedMultiplier()`  
  _public_
- **method** `MovementConfig> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `MovementConfig>> getAssetStore()`
- **ctor** `getAssetStore(MovementConfig.class)`
- **method** `float getAutoJumpObstacleEffectDuration()`  
  _public_
- **method** `float getAutoJumpObstacleMaxAngle()`  
  _public_
- **method** `float getAutoJumpObstacleSpeedLoss()`  
  _public_
- **method** `float getAutoJumpObstacleSprintEffectDuration()`  
  _public_
- **method** `float getAutoJumpObstacleSprintSpeedLoss()`  
  _public_
- **method** `float getBackwardCrouchSpeedMultiplier()`  
  _public_
- **method** `float getBackwardRunSpeedMultiplier()`  
  _public_
- **method** `float getBackwardWalkSpeedMultiplier()`  
  _public_
- **method** `float getBaseSpeed()`  
  _public_
- **method** `float getClimbDownSprintSpeed()`  
  _public_
- **method** `float getClimbSpeed()`  
  _public_
- **method** `float getClimbSpeedLateral()`  
  _public_
- **method** `float getClimbUpSprintSpeed()`  
  _public_
- **method** `float getCollisionExpulsionForce()`  
  _public_
- **method** `float getComboAirSpeedMultiplier()`  
  _public_
- **method** `AssetExtraInfo.Data getExtraData()`  
  _public_
- **method** `float getFallDamagePartialMitigationPercent()`  
  _public_
- **method** `float getFallEffectDuration()`  
  _public_
- **method** `float getFallJumpForce()`  
  _public_
- **method** `float getFallMomentumLoss()`  
  _public_
- **method** `float getForwardCrouchSpeedMultiplier()`  
  _public_
- **method** `float getForwardRunSpeedMultiplier()`  
  _public_
- **method** `float getForwardSprintSpeedMultiplier()`  
  _public_
- **method** `float getForwardWalkSpeedMultiplier()`  
  _public_
- **method** `float getHorizontalFlySpeed()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `float getJumpBufferDuration()`  
  _public_
- **method** `float getJumpBufferMaxYVelocity()`  
  _public_
- **method** `float getJumpForce()`  
  _public_
- **method** `float getMaxFallSpeedRollFullMitigation()`  
  _public_
- **method** `float getMaxFallSpeedToEngageRoll()`  
  _public_
- **method** `float getMaxSpeedMultiplier()`  
  _public_
- **method** `float getMinFallSpeedToEngageRoll()`  
  _public_
- **method** `float getMinSpeedMultiplier()`  
  _public_
- **method** `float getRollExitSpeedModifier()`  
  _public_
- **method** `float getRollStartSpeedModifier()`  
  _public_
- **method** `float getRollTimeToComplete()`  
  _public_
- **method** `float getStrafeCrouchSpeedMultiplier()`  
  _public_
- **method** `float getStrafeRunSpeedMultiplier()`  
  _public_
- **method** `float getStrafeWalkSpeedMultiplier()`  
  _public_
- **method** `float getSwimJumpForce()`  
  _public_
- **method** `float getVariableJumpFallForce()`  
  _public_
- **method** `float getVelocityResistance()`  
  _public_
- **method** `float getVerticalFlySpeed()`  
  _public_
- **method** `float getWishDirectionGravityX()`  
  _public_
- **method** `float getWishDirectionGravityY()`  
  _public_
- **method** `float getWishDirectionWeightX()`  
  _public_
- **method** `float getWishDirectionWeightY()`  
  _public_
- **method** `boolean isAutoJumpDisableJumping()`  
  _public_
- **method** `public MovementConfig(@Nonnull MovementConfig movementConfig)`
- **method** `public MovementConfig(String id)`
- **method** `protected MovementConfig()`
- **method** `new MovementSettings()`
- **method** `MovementSettings toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

