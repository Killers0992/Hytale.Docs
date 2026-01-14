# protocol/CameraAxis.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/CameraAxis.java`

## Types

### class `CameraAxis`

```java
public class CameraAxis
```

#### Fields

- `Rangef angleRange`  
  _public_
- `int arrLen`
- `CameraAxis copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `CameraAxis obj`
- `return obj`
- `CameraAxis other`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `CameraNode[] targetNodes`  
  _public_
- `int targetNodesCount`
- `< targetNodesCount`
- `int targetNodesCount`
- `int targetNodesVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("TargetNodes", targetNodesCount, 4096000)`
- **ctor** `arrayTooLong("TargetNodes", this.targetNodes.length, 4096000)`
- **method** `public CameraAxis()`
- **method** `public CameraAxis(@Nullable Rangef angleRange, @Nullable CameraNode[] targetNodes)`
- **method** `public CameraAxis(@Nonnull CameraAxis other)`
- **method** `new CameraAxis()`
- **method** `new CameraAxis()`
- **method** `CameraAxis clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `CameraAxis deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid array count for TargetNodes")`
- **ctor** `error("TargetNodes exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading TargetNodes")`
- **ctor** `for(int i = 0; i < targetNodesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.angleRange)`
- **ctor** `if(this.angleRange != null)`
- **ctor** `if(this.targetNodes != null)`
- **ctor** `if(targetNodesCount < 0)`
- **ctor** `if(targetNodesCount > 4096000)`
- **ctor** `if(obj instanceof CameraAxis)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("TargetNodes", targetNodesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(targetNodesCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.targetNodes.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(8)`

