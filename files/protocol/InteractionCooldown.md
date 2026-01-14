# protocol/InteractionCooldown.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InteractionCooldown.java`

## Types

### class `InteractionCooldown`

```java
public class InteractionCooldown
```

#### Fields

- `int arrLen`
- `float[] chargeTimes`  
  _public_
- `int chargeTimesCount`
- `< chargeTimesCount`
- `int chargeTimesCount`
- `int chargeTimesOffset`
- `int chargeTimesOffsetSlot`
- `boolean clickBypass`  
  _public_
- `float cooldown`  
  _public_
- `String cooldownId`  
  _public_
- `int cooldownIdLen`
- `int cooldownIdLen`
- `int cooldownIdOffset`
- `int cooldownIdOffsetSlot`
- `InteractionCooldown copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `boolean interruptRecharge`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `InteractionCooldown obj`
- `return obj`
- `InteractionCooldown other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `boolean skipCooldownReset`  
  _public_
- `int sl`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("ChargeTimes", chargeTimesCount, 4096000)`
- **ctor** `arrayTooLong("ChargeTimes", this.chargeTimes.length, 4096000)`
- **method** `InteractionCooldown clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `InteractionCooldown deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 16 bytes")`
- **ctor** `error("Invalid offset for CooldownId")`
- **ctor** `error("Offset out of bounds for CooldownId")`
- **ctor** `error("Invalid string length for CooldownId")`
- **ctor** `error("CooldownId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading CooldownId")`
- **ctor** `error("Invalid offset for ChargeTimes")`
- **ctor** `error("Offset out of bounds for ChargeTimes")`
- **ctor** `error("Invalid array count for ChargeTimes")`
- **ctor** `error("ChargeTimes exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ChargeTimes")`
- **ctor** `for(int i = 0; i < chargeTimesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(varPos1 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.cooldownId)`
- **ctor** `hashCode(this.cooldown)`
- **ctor** `hashCode(this.clickBypass)`
- **ctor** `hashCode(this.chargeTimes)`
- **ctor** `hashCode(this.skipCooldownReset)`
- **ctor** `hashCode(this.interruptRecharge)`
- **ctor** `if(this.cooldownId != null)`
- **ctor** `if(this.chargeTimes != null)`
- **ctor** `if(cooldownIdOffset < 0)`
- **ctor** `if(cooldownIdLen < 0)`
- **ctor** `if(cooldownIdLen > 4096000)`
- **ctor** `if(chargeTimesOffset < 0)`
- **ctor** `if(chargeTimesCount < 0)`
- **ctor** `if(chargeTimesCount > 4096000)`
- **ctor** `if(obj instanceof InteractionCooldown)`
- **method** `public InteractionCooldown()`
- **method** `public InteractionCooldown(@Nullable String cooldownId, float cooldown, boolean clickBypass, @Nullable float[] chargeTimes, boolean skipCooldownReset, boolean interruptRecharge)`
- **method** `public InteractionCooldown(@Nonnull InteractionCooldown other)`
- **method** `new InteractionCooldown()`
- **method** `new InteractionCooldown()`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("CooldownId", cooldownIdLen)`
- **ctor** `negativeLength("ChargeTimes", chargeTimesCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(cooldownIdOffsetSlot, -1)`
- **ctor** `setIntLE(chargeTimesOffsetSlot, -1)`
- **ctor** `stringSize(this.cooldownId)`
- **ctor** `stringTooLong("CooldownId", cooldownIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.chargeTimes.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.clickBypass ? 1 : 0)`
- **ctor** `writeByte(this.skipCooldownReset ? 1 : 0)`
- **ctor** `writeByte(this.interruptRecharge ? 1 : 0)`
- **ctor** `writeFloatLE(this.cooldown)`
- **ctor** `writeFloatLE(item)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.cooldownId, 4096000)`

