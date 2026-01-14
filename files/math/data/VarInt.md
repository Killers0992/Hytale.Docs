# math/data/VarInt.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/data/VarInt.java`

## Types

### class `VarInt`

```java
final class VarInt
```

#### Fields

- `long b`
- `int b`
- `byte[] byteArrayList`
- `int i`
- `int i`
- `<< i`
- `<< i`
- `int i`
- `<< i`
- `<< i`
- `int i`
- `<< i`
- `<< i`
- `byte[] out`
- `return out`
- `long raw`
- `int raw`
- `int raw`
- `byte rb`
- `long temp`
- `int temp`
- `int temp`
- `long value`
- `int value`
- `int value`

#### Methods / Constructors

- **ctor** `for(; i >= 0; i--)`
- **ctor** `for(byte b : bytes)`
- **ctor** `if(i > 63)`
- **ctor** `if(i > 35)`
- **ctor** `if(i > 35)`
- **method** `new IllegalArgumentException("Variable length quantity is too long")`
- **method** `new IllegalArgumentException("Variable length quantity is too long")`
- **method** `new IllegalArgumentException("Variable length quantity is too long")`
- **method** `int readSignedVarInt(@Nonnull DataInput in)`  
  _static_
- **method** `int readSignedVarInt(@Nonnull byte[] bytes)`  
  _static_
- **method** `long readSignedVarLong(@Nonnull DataInput in)`  
  _static_
- **ctor** `readUnsignedVarInt(in)`
- **method** `int readUnsignedVarInt(@Nonnull DataInput in)`  
  _static_
- **ctor** `readUnsignedVarInt(bytes)`
- **method** `int readUnsignedVarInt(@Nonnull byte[] bytes)`  
  _static_
- **ctor** `readUnsignedVarLong(in)`
- **method** `long readUnsignedVarLong(@Nonnull DataInput in)`  
  _static_
- **method** `new UnsupportedOperationException("Do not instantiate.")`
- **method** `private VarInt()`
- **ctor** `writeByte(value & 0x7F | 0x80)`
- **ctor** `writeByte(value & 0x7F)`
- **method** `void writeSignedVarInt(int value, @Nonnull DataOutput out)`  
  _static_
- **method** `byte[] writeSignedVarInt(int value)`  
  _static_
- **method** `void writeSignedVarLong(long value, @Nonnull DataOutput out)`  
  _static_
- **ctor** `writeUnsignedVarInt(value << 1 ^ value >> 31, out)`
- **method** `void writeUnsignedVarInt(int value, @Nonnull DataOutput out)`  
  _static_
- **method** `return writeUnsignedVarInt(value << 1 ^ value >> 31)`
- **method** `byte[] writeUnsignedVarInt(int value)`  
  _static_
- **ctor** `writeUnsignedVarLong(value << 1L ^ value >> 63L, out)`
- **method** `void writeUnsignedVarLong(long value, @Nonnull DataOutput out)`  
  _static_

