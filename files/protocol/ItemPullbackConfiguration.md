# protocol/ItemPullbackConfiguration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemPullbackConfiguration.java`

## Types

### class `ItemPullbackConfiguration`

```java
public class ItemPullbackConfiguration
```

#### Fields

- `ItemPullbackConfiguration copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Vector3f leftOffsetOverride`  
  _public_
- `Vector3f leftRotationOverride`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `ItemPullbackConfiguration obj`
- `return obj`
- `ItemPullbackConfiguration other`
- `Vector3f rightOffsetOverride`  
  _public_
- `Vector3f rightRotationOverride`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ItemPullbackConfiguration clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ItemPullbackConfiguration deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 13)`
- **ctor** `deserialize(buf, offset + 25)`
- **ctor** `deserialize(buf, offset + 37)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 49 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.leftOffsetOverride, this.leftRotationOverride, this.rightOffsetOverride, this.rightRotationOverride })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.leftOffsetOverride != null)`
- **ctor** `if(this.leftRotationOverride != null)`
- **ctor** `if(this.rightOffsetOverride != null)`
- **ctor** `if(this.rightRotationOverride != null)`
- **ctor** `if(obj instanceof ItemPullbackConfiguration)`
- **method** `public ItemPullbackConfiguration()`
- **method** `public ItemPullbackConfiguration(@Nullable Vector3f leftOffsetOverride, @Nullable Vector3f leftRotationOverride, @Nullable Vector3f rightOffsetOverride, @Nullable Vector3f rightRotationOverride)`
- **method** `public ItemPullbackConfiguration(@Nonnull ItemPullbackConfiguration other)`
- **method** `new ItemPullbackConfiguration()`
- **method** `new ItemPullbackConfiguration()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

