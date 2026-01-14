# protocol/packets/buildertools/BuilderToolOnUseInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolOnUseInteraction.java`

## Types

### class `BuilderToolOnUseInteraction`

```java
public class BuilderToolOnUseInteraction implements Packet /* */
```

#### Fields

- `BuilderToolOnUseInteraction copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `boolean isAltPlaySculptBrushModDown`  
  _public_
- `boolean isDoServerRaytraceForPosition`  
  _public_
- `boolean isHoldDownInteraction`  
  _public_
- `boolean isShowEditNotifications`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxLengthToolIgnoreHistory`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BuilderToolOnUseInteraction obj`
- `return obj`
- `int offsetForPaintModeX`  
  _public_
- `int offsetForPaintModeY`  
  _public_
- `int offsetForPaintModeZ`  
  _public_
- `BuilderToolOnUseInteraction other`
- `int PACKET_ID`  
  _final_
- `float raycastDirectionX`  
  _public_
- `float raycastDirectionY`  
  _public_
- `float raycastDirectionZ`  
  _public_
- `float raycastOriginX`  
  _public_
- `float raycastOriginY`  
  _public_
- `float raycastOriginZ`  
  _public_
- `return true`
- `InteractionType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int x`  
  _public_
- `int y`  
  _public_
- `int z`  
  _public_

#### Methods / Constructors

- **method** `public BuilderToolOnUseInteraction(@Nonnull InteractionType type, int x, int y, int z, int offsetForPaintModeX, int offsetForPaintModeY, int offsetForPaintModeZ, boolean isAltPlaySculptBrushModDown, boolean isHoldDownInteraction, boolean isDoServerRaytraceForPosition, boolean isShowEditNotifications, int maxLengthToolIgnoreHistory, float raycastOriginX, float raycastOriginY, float raycastOriginZ, float raycastDirectionX, float raycastDirectionY, float raycastDirectionZ)`
- **method** `public BuilderToolOnUseInteraction(@Nonnull BuilderToolOnUseInteraction other)`
- **method** `new BuilderToolOnUseInteraction()`
- **method** `new BuilderToolOnUseInteraction()`
- **method** `public BuilderToolOnUseInteraction()`
- **method** `BuilderToolOnUseInteraction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolOnUseInteraction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 57 bytes")`
- **ctor** `getFloatLE(offset + 33)`
- **ctor** `getFloatLE(offset + 37)`
- **ctor** `getFloatLE(offset + 41)`
- **ctor** `getFloatLE(offset + 45)`
- **ctor** `getFloatLE(offset + 49)`
- **ctor** `getFloatLE(offset + 53)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 29)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolOnUseInteraction)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.isAltPlaySculptBrushModDown ? 1 : 0)`
- **ctor** `writeByte(this.isHoldDownInteraction ? 1 : 0)`
- **ctor** `writeByte(this.isDoServerRaytraceForPosition ? 1 : 0)`
- **ctor** `writeByte(this.isShowEditNotifications ? 1 : 0)`
- **ctor** `writeFloatLE(this.raycastOriginX)`
- **ctor** `writeFloatLE(this.raycastOriginY)`
- **ctor** `writeFloatLE(this.raycastOriginZ)`
- **ctor** `writeFloatLE(this.raycastDirectionX)`
- **ctor** `writeFloatLE(this.raycastDirectionY)`
- **ctor** `writeFloatLE(this.raycastDirectionZ)`
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.y)`
- **ctor** `writeIntLE(this.z)`
- **ctor** `writeIntLE(this.offsetForPaintModeX)`
- **ctor** `writeIntLE(this.offsetForPaintModeY)`
- **ctor** `writeIntLE(this.offsetForPaintModeZ)`
- **ctor** `writeIntLE(this.maxLengthToolIgnoreHistory)`

