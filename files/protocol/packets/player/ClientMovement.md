# protocol/packets/player/ClientMovement.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/ClientMovement.java`

## Types

### class `ClientMovement`

```java
public class ClientMovement implements Packet
```

#### Fields

- `Position absolutePosition`  
  _public_
- `Direction bodyOrientation`  
  _public_
- `ClientMovement copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `Direction lookOrientation`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int mountedTo`  
  _public_
- `MovementStates movementStates`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte[] nullBits`
- `byte[] nullBits`
- `ClientMovement obj`
- `return obj`
- `ClientMovement other`
- `int PACKET_ID`  
  _final_
- `HalfFloatPosition relativePosition`  
  _public_
- `MovementStates riderMovementStates`  
  _public_
- `TeleportAck teleportAck`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `Vector3d velocity`  
  _public_
- `Position wishMovement`  
  _public_

#### Methods / Constructors

- **method** `public ClientMovement(@Nullable MovementStates movementStates, @Nullable HalfFloatPosition relativePosition, @Nullable Position absolutePosition, @Nullable Direction bodyOrientation, @Nullable Direction lookOrientation, @Nullable TeleportAck teleportAck, @Nullable Position wishMovement, @Nullable Vector3d velocity, int mountedTo, @Nullable MovementStates riderMovementStates)`
- **method** `public ClientMovement()`
- **method** `public ClientMovement(@Nonnull ClientMovement other)`
- **method** `new ClientMovement()`
- **method** `new ClientMovement()`
- **method** `ClientMovement clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ClientMovement deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 2)`
- **ctor** `deserialize(buf, offset + 24)`
- **ctor** `deserialize(buf, offset + 30)`
- **ctor** `deserialize(buf, offset + 54)`
- **ctor** `deserialize(buf, offset + 66)`
- **ctor** `deserialize(buf, offset + 78)`
- **ctor** `deserialize(buf, offset + 79)`
- **ctor** `deserialize(buf, offset + 103)`
- **ctor** `deserialize(buf, offset + 131)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 153 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 127)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.movementStates != null)`
- **ctor** `if(this.relativePosition != null)`
- **ctor** `if(this.absolutePosition != null)`
- **ctor** `if(this.bodyOrientation != null)`
- **ctor** `if(this.lookOrientation != null)`
- **ctor** `if(this.teleportAck != null)`
- **ctor** `if(this.wishMovement != null)`
- **ctor** `if(this.velocity != null)`
- **ctor** `if(this.riderMovementStates != null)`
- **ctor** `if(obj instanceof ClientMovement)`
- **ctor** `readBytes(buf, offset, 2)`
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
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeBytes(nullBits)`
- **ctor** `writeIntLE(this.mountedTo)`
- **ctor** `writeZero(22)`
- **ctor** `writeZero(6)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(22)`

