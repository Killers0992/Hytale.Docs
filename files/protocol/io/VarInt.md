# protocol/io/VarInt.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/io/VarInt.java`

## Types

### class `VarInt`

```java
final class VarInt
```

#### Fields

- `byte b`
- `byte b`
- `int pos`
- `int pos`
- `<< shift`
- `<< shift`
- `int value`
- `return value`
- `int value`
- `return value`

#### Methods / Constructors

- **ctor** `getByte(pos++)`
- **ctor** `if(value < 0)`
- **method** `new IllegalArgumentException("VarInt cannot encode negative values: " + value)`
- **method** `int length(@Nonnull ByteBuf buf, int index)`  
  _static_
- **method** `int peek(@Nonnull ByteBuf buf, int index)`  
  _static_
- **method** `int read(@Nonnull ByteBuf buf)`  
  _static_
- **ctor** `readByte()`
- **method** `int size(int value)`  
  _static_
- **ctor** `while(true)`
- **method** `void write(@Nonnull ByteBuf buf, int value)`  
  _static_
- **ctor** `writeByte(value & 0x7F | 0x80)`
- **ctor** `writeByte(value)`

