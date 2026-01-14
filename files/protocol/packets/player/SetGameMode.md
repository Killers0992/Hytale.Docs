# protocol/packets/player/SetGameMode.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/SetGameMode.java`

## Types

### class `SetGameMode`

```java
public class SetGameMode implements Packet /* */
```

#### Fields

- `SetGameMode copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `GameMode gameMode`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SetGameMode obj`
- `return obj`
- `SetGameMode other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetGameMode clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetGameMode deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.gameMode, other.gameMode)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.gameMode })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetGameMode)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetGameMode(@Nonnull GameMode gameMode)`
- **method** `public SetGameMode(@Nonnull SetGameMode other)`
- **method** `new SetGameMode()`
- **method** `new SetGameMode()`
- **method** `public SetGameMode()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_

