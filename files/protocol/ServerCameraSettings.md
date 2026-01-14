# protocol/ServerCameraSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ServerCameraSettings.java`

## Types

### class `ServerCameraSettings`

```java
public class ServerCameraSettings
```

#### Fields

- `boolean allowPitchControls`  
  _public_
- `ApplyLookType applyLookType`  
  _public_
- `ApplyMovementType applyMovementType`  
  _public_
- `int attachedToEntityId`  
  _public_
- `AttachedToType attachedToType`  
  _public_
- `CanMoveType canMoveType`  
  _public_
- `ServerCameraSettings copy`
- `return copy`
- `boolean displayCursor`  
  _public_
- `boolean displayReticle`  
  _public_
- `float distance`  
  _public_
- `boolean eyeOffset`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean isFirstPerson`  
  _public_
- `Vector2f lookMultiplier`  
  _public_
- `int MAX_SIZE`  
  _final_
- `MouseInputTargetType mouseInputTargetType`  
  _public_
- `MouseInputType mouseInputType`  
  _public_
- `Direction movementForceRotation`  
  _public_
- `MovementForceRotationType movementForceRotationType`  
  _public_
- `Vector3f movementMultiplier`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `ServerCameraSettings obj`
- `return obj`
- `ServerCameraSettings other`
- `Vector3f planeNormal`  
  _public_
- `Position position`  
  _public_
- `PositionDistanceOffsetType positionDistanceOffsetType`  
  _public_
- `float positionLerpSpeed`  
  _public_
- `Position positionOffset`  
  _public_
- `PositionType positionType`  
  _public_
- `Direction rotation`  
  _public_
- `float rotationLerpSpeed`  
  _public_
- `Direction rotationOffset`  
  _public_
- `RotationType rotationType`  
  _public_
- `boolean sendMouseMotion`  
  _public_
- `boolean skipCharacterPhysics`  
  _public_
- `float speedModifier`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ServerCameraSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ServerCameraSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 25)`
- **ctor** `deserialize(buf, offset + 44)`
- **ctor** `deserialize(buf, offset + 68)`
- **ctor** `deserialize(buf, offset + 81)`
- **ctor** `deserialize(buf, offset + 106)`
- **ctor** `deserialize(buf, offset + 120)`
- **ctor** `deserialize(buf, offset + 133)`
- **ctor** `deserialize(buf, offset + 142)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 154 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 9)`
- **ctor** `getFloatLE(offset + 13)`
- **ctor** `getIntLE(offset + 38)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.movementForceRotation != null)`
- **ctor** `if(this.positionOffset != null)`
- **ctor** `if(this.rotationOffset != null)`
- **ctor** `if(this.position != null)`
- **ctor** `if(this.rotation != null)`
- **ctor** `if(this.movementMultiplier != null)`
- **ctor** `if(this.lookMultiplier != null)`
- **ctor** `if(this.planeNormal != null)`
- **ctor** `if(obj instanceof ServerCameraSettings)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `public ServerCameraSettings(float positionLerpSpeed, float rotationLerpSpeed, float distance, float speedModifier, boolean allowPitchControls, boolean displayCursor, boolean displayReticle, @Nonnull MouseInputTargetType mouseInputTargetType, boolean sendMouseMotion, boolean skipCharacterPhysics, boolean isFirstPerson, @Nonnull MovementForceRotationType movementForceRotationType, @Nullable Direction movementForceRotation, @Nonnull AttachedToType attachedToType, int attachedToEntityId, boolean eyeOffset, @Nonnull PositionDistanceOffsetType positionDistanceOffsetType, @Nullable Position positionOffset, @Nullable Direction rotationOffset, @Nonnull PositionType positionType, @Nullable Position position, @Nonnull RotationType rotationType, @Nullable Direction rotation, @Nonnull CanMoveType canMoveType, @Nonnull ApplyMovementType applyMovementType, @Nullable Vector3f movementMultiplier, @Nonnull ApplyLookType applyLookType, @Nullable Vector2f lookMultiplier, @Nonnull MouseInputType mouseInputType, @Nullable Vector3f planeNormal)`
- **method** `public ServerCameraSettings(@Nonnull ServerCameraSettings other)`
- **method** `new ServerCameraSettings()`
- **method** `new ServerCameraSettings()`
- **method** `public ServerCameraSettings()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.allowPitchControls ? 1 : 0)`
- **ctor** `writeByte(this.displayCursor ? 1 : 0)`
- **ctor** `writeByte(this.displayReticle ? 1 : 0)`
- **ctor** `writeByte(this.sendMouseMotion ? 1 : 0)`
- **ctor** `writeByte(this.skipCharacterPhysics ? 1 : 0)`
- **ctor** `writeByte(this.isFirstPerson ? 1 : 0)`
- **ctor** `writeByte(this.eyeOffset ? 1 : 0)`
- **ctor** `writeFloatLE(this.positionLerpSpeed)`
- **ctor** `writeFloatLE(this.rotationLerpSpeed)`
- **ctor** `writeFloatLE(this.distance)`
- **ctor** `writeFloatLE(this.speedModifier)`
- **ctor** `writeIntLE(this.attachedToEntityId)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(12)`

