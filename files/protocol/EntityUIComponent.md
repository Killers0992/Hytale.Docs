# protocol/EntityUIComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/EntityUIComponent.java`

## Types

### class `EntityUIComponent`

```java
public class EntityUIComponent
```

#### Fields

- `int arrLen`
- `< arrLen`
- `CombatTextEntityUIComponentAnimationEvent[] combatTextAnimationEvents`  
  _public_
- `int combatTextAnimationEventsCount`
- `< combatTextAnimationEventsCount`
- `int combatTextAnimationEventsCount`
- `int combatTextAnimationEventsVarLen`
- `Color combatTextColor`  
  _public_
- `float combatTextDuration`  
  _public_
- `float combatTextFontSize`  
  _public_
- `float combatTextHitAngleModifierStrength`  
  _public_
- `RangeVector2f combatTextRandomPositionOffsetRange`  
  _public_
- `float combatTextViewportMargin`  
  _public_
- `EntityUIComponent copy`
- `return copy`
- `int entityStatIndex`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Vector2f hitboxOffset`  
  _public_
- `int i`
- `int i`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `EntityUIComponent obj`
- `return obj`
- `EntityUIComponent other`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `return true`
- `EntityUIType type`  
  _public_
- `boolean unknown`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("CombatTextAnimationEvents", combatTextAnimationEventsCount, 4096000)`
- **ctor** `arrayTooLong("CombatTextAnimationEvents", this.combatTextAnimationEvents.length, 4096000)`
- **method** `EntityUIComponent clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeSize()`  
  _public_
- **method** `EntityUIComponent deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 2)`
- **ctor** `deserialize(buf, offset + 15)`
- **ctor** `deserialize(buf, offset + 48)`
- **ctor** `deserialize(buf, pos)`
- **method** `public EntityUIComponent(@Nonnull EntityUIType type, @Nullable Vector2f hitboxOffset, boolean unknown, int entityStatIndex, @Nullable RangeVector2f combatTextRandomPositionOffsetRange, float combatTextViewportMargin, float combatTextDuration, float combatTextHitAngleModifierStrength, float combatTextFontSize, @Nullable Color combatTextColor, @Nullable CombatTextEntityUIComponentAnimationEvent[] combatTextAnimationEvents)`
- **method** `public EntityUIComponent(@Nonnull EntityUIComponent other)`
- **method** `new EntityUIComponent()`
- **method** `new EntityUIComponent()`
- **method** `public EntityUIComponent()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 51 bytes")`
- **ctor** `error("Invalid array count for CombatTextAnimationEvents")`
- **ctor** `error("CombatTextAnimationEvents exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading CombatTextAnimationEvents")`
- **ctor** `for(int i = 0; i < combatTextAnimationEventsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 32)`
- **ctor** `getFloatLE(offset + 36)`
- **ctor** `getFloatLE(offset + 40)`
- **ctor** `getFloatLE(offset + 44)`
- **ctor** `getIntLE(offset + 11)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.type)`
- **ctor** `hashCode(this.hitboxOffset)`
- **ctor** `hashCode(this.unknown)`
- **ctor** `hashCode(this.entityStatIndex)`
- **ctor** `hashCode(this.combatTextRandomPositionOffsetRange)`
- **ctor** `hashCode(this.combatTextViewportMargin)`
- **ctor** `hashCode(this.combatTextDuration)`
- **ctor** `hashCode(this.combatTextHitAngleModifierStrength)`
- **ctor** `hashCode(this.combatTextFontSize)`
- **ctor** `hashCode(this.combatTextColor)`
- **ctor** `if(this.hitboxOffset != null)`
- **ctor** `if(this.combatTextRandomPositionOffsetRange != null)`
- **ctor** `if(this.combatTextColor != null)`
- **ctor** `if(this.combatTextAnimationEvents != null)`
- **ctor** `if(combatTextAnimationEventsCount < 0)`
- **ctor** `if(combatTextAnimationEventsCount > 4096000)`
- **ctor** `if(obj instanceof EntityUIComponent)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("CombatTextAnimationEvents", combatTextAnimationEventsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `size(combatTextAnimationEventsCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.combatTextAnimationEvents.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.unknown ? 1 : 0)`
- **ctor** `writeFloatLE(this.combatTextViewportMargin)`
- **ctor** `writeFloatLE(this.combatTextDuration)`
- **ctor** `writeFloatLE(this.combatTextHitAngleModifierStrength)`
- **ctor** `writeFloatLE(this.combatTextFontSize)`
- **ctor** `writeIntLE(this.entityStatIndex)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(17)`
- **ctor** `writeZero(3)`

