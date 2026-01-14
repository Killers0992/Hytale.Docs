# protocol/CombatTextEntityUIComponentAnimationEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/CombatTextEntityUIComponentAnimationEvent.java`

## Types

### class `CombatTextEntityUIComponentAnimationEvent`

```java
public class CombatTextEntityUIComponentAnimationEvent
```

#### Fields

- `CombatTextEntityUIComponentAnimationEvent copy`
- `return copy`
- `float endAt`  
  _public_
- `float endOpacity`  
  _public_
- `float endScale`  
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
- `CombatTextEntityUIComponentAnimationEvent obj`
- `return obj`
- `CombatTextEntityUIComponentAnimationEvent other`
- `Vector2f positionOffset`  
  _public_
- `float startAt`  
  _public_
- `float startOpacity`  
  _public_
- `float startScale`  
  _public_
- `return true`
- `CombatTextEntityUIAnimationEventType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `CombatTextEntityUIComponentAnimationEvent clone()`  
  _public_
- **method** `public CombatTextEntityUIComponentAnimationEvent(@Nonnull CombatTextEntityUIAnimationEventType type, float startAt, float endAt, float startScale, float endScale, @Nullable Vector2f positionOffset, float startOpacity, float endOpacity)`
- **method** `public CombatTextEntityUIComponentAnimationEvent(@Nonnull CombatTextEntityUIComponentAnimationEvent other)`
- **method** `new CombatTextEntityUIComponentAnimationEvent()`
- **method** `new CombatTextEntityUIComponentAnimationEvent()`
- **method** `public CombatTextEntityUIComponentAnimationEvent()`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `CombatTextEntityUIComponentAnimationEvent deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 18)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 34 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 2)`
- **ctor** `getFloatLE(offset + 6)`
- **ctor** `getFloatLE(offset + 10)`
- **ctor** `getFloatLE(offset + 14)`
- **ctor** `getFloatLE(offset + 26)`
- **ctor** `getFloatLE(offset + 30)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.positionOffset != null)`
- **ctor** `if(obj instanceof CombatTextEntityUIComponentAnimationEvent)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.startAt)`
- **ctor** `writeFloatLE(this.endAt)`
- **ctor** `writeFloatLE(this.startScale)`
- **ctor** `writeFloatLE(this.endScale)`
- **ctor** `writeFloatLE(this.startOpacity)`
- **ctor** `writeFloatLE(this.endOpacity)`
- **ctor** `writeZero(8)`

