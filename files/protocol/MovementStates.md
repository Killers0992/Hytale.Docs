# protocol/MovementStates.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/MovementStates.java`

## Types

### class `MovementStates`

```java
public class MovementStates
```

#### Fields

- `boolean climbing`  
  _public_
- `MovementStates copy`
- `return copy`
- `boolean crouching`  
  _public_
- `boolean falling`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean flying`  
  _public_
- `boolean forcedCrouching`  
  _public_
- `boolean gliding`  
  _public_
- `boolean horizontalIdle`  
  _public_
- `boolean idle`  
  _public_
- `boolean inFluid`  
  _public_
- `boolean jumping`  
  _public_
- `boolean mantling`  
  _public_
- `int MAX_SIZE`  
  _final_
- `boolean mounting`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `MovementStates obj`
- `return obj`
- `boolean onGround`  
  _public_
- `MovementStates other`
- `boolean rolling`  
  _public_
- `boolean running`  
  _public_
- `boolean sitting`  
  _public_
- `boolean sleeping`  
  _public_
- `boolean sliding`  
  _public_
- `boolean sprinting`  
  _public_
- `boolean swimJumping`  
  _public_
- `boolean swimming`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `boolean walking`  
  _public_

#### Methods / Constructors

- **method** `MovementStates clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `MovementStates deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 22 bytes")`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof MovementStates)`
- **method** `public MovementStates()`
- **method** `public MovementStates(boolean idle, boolean horizontalIdle, boolean jumping, boolean flying, boolean walking, boolean running, boolean sprinting, boolean crouching, boolean forcedCrouching, boolean falling, boolean climbing, boolean inFluid, boolean swimming, boolean swimJumping, boolean onGround, boolean mantling, boolean sliding, boolean mounting, boolean rolling, boolean sitting, boolean gliding, boolean sleeping)`
- **method** `public MovementStates(@Nonnull MovementStates other)`
- **method** `new MovementStates()`
- **method** `new MovementStates()`
- **ctor** `return(this.idle == other.idle && this.horizontalIdle == other.horizontalIdle && this.jumping == other.jumping && this.flying == other.flying && this.walking == other.walking && this.running == other.running && this.sprinting == other.sprinting && this.crouching == other.crouching && this.forcedCrouching == other.forcedCrouching && this.falling == other.falling && this.climbing == other.climbing && this.inFluid == other.inFluid && this.swimming == other.swimming && this.swimJumping == other.swimJumping && this.onGround == other.onGround && this.mantling == other.mantling && this.sliding == other.sliding && this.mounting == other.mounting && this.rolling == other.rolling && this.sitting == other.sitting && this.gliding == other.gliding && this.sleeping == other.sleeping)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.idle ? 1 : 0)`
- **ctor** `writeByte(this.horizontalIdle ? 1 : 0)`
- **ctor** `writeByte(this.jumping ? 1 : 0)`
- **ctor** `writeByte(this.flying ? 1 : 0)`
- **ctor** `writeByte(this.walking ? 1 : 0)`
- **ctor** `writeByte(this.running ? 1 : 0)`
- **ctor** `writeByte(this.sprinting ? 1 : 0)`
- **ctor** `writeByte(this.crouching ? 1 : 0)`
- **ctor** `writeByte(this.forcedCrouching ? 1 : 0)`
- **ctor** `writeByte(this.falling ? 1 : 0)`
- **ctor** `writeByte(this.climbing ? 1 : 0)`
- **ctor** `writeByte(this.inFluid ? 1 : 0)`
- **ctor** `writeByte(this.swimming ? 1 : 0)`
- **ctor** `writeByte(this.swimJumping ? 1 : 0)`
- **ctor** `writeByte(this.onGround ? 1 : 0)`
- **ctor** `writeByte(this.mantling ? 1 : 0)`
- **ctor** `writeByte(this.sliding ? 1 : 0)`
- **ctor** `writeByte(this.mounting ? 1 : 0)`
- **ctor** `writeByte(this.rolling ? 1 : 0)`
- **ctor** `writeByte(this.sitting ? 1 : 0)`
- **ctor** `writeByte(this.gliding ? 1 : 0)`
- **ctor** `writeByte(this.sleeping ? 1 : 0)`

