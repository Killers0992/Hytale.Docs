# protocol/ModelVFX.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ModelVFX.java`

## Types

### class `ModelVFX`

```java
public class ModelVFX
```

#### Fields

- `float animationDuration`  
  _public_
- `Vector2f animationRange`  
  _public_
- `ModelVFX copy`
- `return copy`
- `CurveType curveType`  
  _public_
- `EffectDirection effectDirection`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Color highlightColor`  
  _public_
- `float highlightThickness`  
  _public_
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idVarLen`
- `LoopOption loopOption`  
  _public_
- `int MAX_SIZE`  
  _final_
- `Vector2f noiseScale`  
  _public_
- `Vector2f noiseScrollSpeed`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ModelVFX obj`
- `return obj`
- `ModelVFX other`
- `int pos`
- `int pos`
- `int pos`
- `Color postColor`  
  _public_
- `float postColorOpacity`  
  _public_
- `int size`
- `return size`
- `int sl`
- `SwitchTo switchTo`  
  _public_
- `return true`
- `boolean useBloomOnHighlight`  
  _public_
- `boolean useProgessiveHighlight`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ModelVFX clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ModelVFX deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 7)`
- **ctor** `deserialize(buf, offset + 17)`
- **ctor** `deserialize(buf, offset + 26)`
- **ctor** `deserialize(buf, offset + 34)`
- **ctor** `deserialize(buf, offset + 42)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 49 bytes")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 3)`
- **ctor** `getFloatLE(offset + 20)`
- **ctor** `getFloatLE(offset + 45)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.animationRange != null)`
- **ctor** `if(this.highlightColor != null)`
- **ctor** `if(this.noiseScale != null)`
- **ctor** `if(this.noiseScrollSpeed != null)`
- **ctor** `if(this.postColor != null)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(obj instanceof ModelVFX)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public ModelVFX(@Nullable String id, @Nonnull SwitchTo switchTo, @Nonnull EffectDirection effectDirection, float animationDuration, @Nullable Vector2f animationRange, @Nonnull LoopOption loopOption, @Nonnull CurveType curveType, @Nullable Color highlightColor, float highlightThickness, boolean useBloomOnHighlight, boolean useProgessiveHighlight, @Nullable Vector2f noiseScale, @Nullable Vector2f noiseScrollSpeed, @Nullable Color postColor, float postColorOpacity)`
- **method** `public ModelVFX(@Nonnull ModelVFX other)`
- **method** `new ModelVFX()`
- **method** `new ModelVFX()`
- **method** `public ModelVFX()`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.useBloomOnHighlight ? 1 : 0)`
- **ctor** `writeByte(this.useProgessiveHighlight ? 1 : 0)`
- **ctor** `writeFloatLE(this.animationDuration)`
- **ctor** `writeFloatLE(this.highlightThickness)`
- **ctor** `writeFloatLE(this.postColorOpacity)`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(3)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(3)`

