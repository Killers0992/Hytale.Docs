# protocol/packets/world/SleepClock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/SleepClock.java`

## Types

### class `SleepClock`

```java
public class SleepClock
```

#### Fields

- `SleepClock copy`
- `return copy`
- `float durationSeconds`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `SleepClock obj`
- `return obj`
- `SleepClock other`
- `float progress`  
  _public_
- `InstantData startGametime`  
  _public_
- `InstantData targetGametime`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SleepClock clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SleepClock deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 13)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 33 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 25)`
- **ctor** `getFloatLE(offset + 29)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.startGametime != null)`
- **ctor** `if(this.targetGametime != null)`
- **ctor** `if(obj instanceof SleepClock)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `public SleepClock()`
- **method** `public SleepClock(@Nullable InstantData startGametime, @Nullable InstantData targetGametime, float progress, float durationSeconds)`
- **method** `public SleepClock(@Nonnull SleepClock other)`
- **method** `new SleepClock()`
- **method** `new SleepClock()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.progress)`
- **ctor** `writeFloatLE(this.durationSeconds)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

