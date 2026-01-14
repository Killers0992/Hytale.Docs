# protocol/WeatherParticle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/WeatherParticle.java`

## Types

### class `WeatherParticle`

```java
public class WeatherParticle
```

#### Fields

- `Color color`  
  _public_
- `WeatherParticle copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean isOvergroundOnly`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `WeatherParticle obj`
- `return obj`
- `WeatherParticle other`
- `int pos`
- `int pos`
- `int pos`
- `float positionOffsetMultiplier`  
  _public_
- `float scale`  
  _public_
- `int size`
- `return size`
- `int sl`
- `String systemId`  
  _public_
- `int systemIdLen`
- `int systemIdLen`
- `int systemIdVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `WeatherParticle clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `WeatherParticle deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid string length for SystemId")`
- **ctor** `error("SystemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading SystemId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 9)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.color != null)`
- **ctor** `if(systemIdLen < 0)`
- **ctor** `if(systemIdLen > 4096000)`
- **ctor** `if(obj instanceof WeatherParticle)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("SystemId", systemIdLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `stringSize(this.systemId)`
- **ctor** `stringTooLong("SystemId", systemIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public WeatherParticle()`
- **method** `public WeatherParticle(@Nullable String systemId, @Nullable Color color, float scale, boolean isOvergroundOnly, float positionOffsetMultiplier)`
- **method** `public WeatherParticle(@Nonnull WeatherParticle other)`
- **method** `new WeatherParticle()`
- **method** `new WeatherParticle()`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.isOvergroundOnly ? 1 : 0)`
- **ctor** `writeFloatLE(this.scale)`
- **ctor** `writeFloatLE(this.positionOffsetMultiplier)`
- **ctor** `writeVarString(buf, this.systemId, 4096000)`
- **ctor** `writeZero(3)`

