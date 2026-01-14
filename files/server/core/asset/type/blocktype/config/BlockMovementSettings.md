# server/core/asset/type/blocktype/config/BlockMovementSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/BlockMovementSettings.java`

## Types

### class `BlockMovementSettings`

```java
public class BlockMovementSettings implements NetworkSerializable<BlockMovementSettings> /* */
```

#### Fields

- `float bounceVelocity`  
  _private_
- `float climbDownSpeedMultiplier`  
  _private_
- `float climbLateralSpeedMultiplier`  
  _private_
- `float climbUpSpeedMultiplier`  
  _private_
- `BuilderCodec<BlockMovementSettings> CODEC`  
  _final_
- `float drag`  
  _private_
- `float friction`  
  _private_
- `float horizontalSpeedMultiplier`  
  _private_
- `boolean isBouncy`  
  _private_
- `boolean isClimbable`  
  _private_
- `float jumpForceMultiplier`  
  _private_
- `BlockMovementSettings packet`
- `return packet`
- `float terminalVelocityModifier`  
  _private_

#### Methods / Constructors

- **method** `public BlockMovementSettings(boolean isClimbable, boolean isBouncy, float bounceVelocity, float drag, float friction, float climbUpSpeed, float climbDownSpeed, float climbLateralSpeedMultiplier, float terminalVelocityModifier, float horizontalSpeedMultiplier, float jumpForceMultiplier)`
- **method** `new BlockMovementSettings()`
- **method** `protected BlockMovementSettings()`
- **ctor** `build()`
- **method** `float getBounceVelocity()`  
  _public_
- **method** `float getClimbDownSpeedMultiplier()`  
  _public_
- **method** `float getClimbLateralSpeedMultiplier()`  
  _public_
- **method** `float getClimbUpSpeedMultiplier()`  
  _public_
- **method** `float getDrag()`  
  _public_
- **method** `float getFriction()`  
  _public_
- **method** `float getHorizontalSpeedMultiplier()`  
  _public_
- **method** `float getTerminalVelocityModifier()`  
  _public_
- **method** `boolean isBouncy()`  
  _public_
- **method** `boolean isClimbable()`  
  _public_
- **method** `float jumpForceMultiplier()`  
  _public_
- **method** `BlockMovementSettings toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

