# protocol/packets/buildertools/BuilderToolLaserPointer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolLaserPointer.java`

## Types

### class `BuilderToolLaserPointer`

```java
public class BuilderToolLaserPointer implements Packet /* */
```

#### Fields

- `int color`  
  _public_
- `BuilderToolLaserPointer copy`
- `return copy`
- `int durationMs`  
  _public_
- `float endX`  
  _public_
- `float endY`  
  _public_
- `float endZ`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BuilderToolLaserPointer obj`
- `return obj`
- `BuilderToolLaserPointer other`
- `int PACKET_ID`  
  _final_
- `int playerNetworkId`  
  _public_
- `float startX`  
  _public_
- `float startY`  
  _public_
- `float startZ`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolLaserPointer()`
- **method** `public BuilderToolLaserPointer(int playerNetworkId, float startX, float startY, float startZ, float endX, float endY, float endZ, int color, int durationMs)`
- **method** `public BuilderToolLaserPointer(@Nonnull BuilderToolLaserPointer other)`
- **method** `new BuilderToolLaserPointer()`
- **method** `new BuilderToolLaserPointer()`
- **method** `BuilderToolLaserPointer clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolLaserPointer deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 36 bytes")`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **ctor** `getFloatLE(offset + 16)`
- **ctor** `getFloatLE(offset + 20)`
- **ctor** `getFloatLE(offset + 24)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 28)`
- **ctor** `getIntLE(offset + 32)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolLaserPointer)`
- **ctor** `return(this.playerNetworkId == other.playerNetworkId && this.startX == other.startX && this.startY == other.startY && this.startZ == other.startZ && this.endX == other.endX && this.endY == other.endY && this.endZ == other.endZ && this.color == other.color && this.durationMs == other.durationMs)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.startX)`
- **ctor** `writeFloatLE(this.startY)`
- **ctor** `writeFloatLE(this.startZ)`
- **ctor** `writeFloatLE(this.endX)`
- **ctor** `writeFloatLE(this.endY)`
- **ctor** `writeFloatLE(this.endZ)`
- **ctor** `writeIntLE(this.playerNetworkId)`
- **ctor** `writeIntLE(this.color)`
- **ctor** `writeIntLE(this.durationMs)`

