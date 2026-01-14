# protocol/packets/worldmap/BiomeData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/worldmap/BiomeData.java`

## Types

### class `BiomeData`

```java
public class BiomeData
```

#### Fields

- `int biomeColor`  
  _public_
- `String biomeName`  
  _public_
- `int biomeNameLen`
- `int biomeNameLen`
- `int biomeNameOffset`
- `int biomeNameOffsetSlot`
- `BiomeData copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `BiomeData obj`
- `return obj`
- `BiomeData other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int zoneId`  
  _public_
- `String zoneName`  
  _public_
- `int zoneNameLen`
- `int zoneNameLen`
- `int zoneNameOffset`
- `int zoneNameOffsetSlot`

#### Methods / Constructors

- **method** `public BiomeData()`
- **method** `public BiomeData(int zoneId, @Nullable String zoneName, @Nullable String biomeName, int biomeColor)`
- **method** `public BiomeData(@Nonnull BiomeData other)`
- **method** `new BiomeData()`
- **method** `new BiomeData()`
- **method** `BiomeData clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BiomeData deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 17 bytes")`
- **ctor** `error("Invalid offset for ZoneName")`
- **ctor** `error("Offset out of bounds for ZoneName")`
- **ctor** `error("Invalid string length for ZoneName")`
- **ctor** `error("ZoneName exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ZoneName")`
- **ctor** `error("Invalid offset for BiomeName")`
- **ctor** `error("Offset out of bounds for BiomeName")`
- **ctor** `error("Invalid string length for BiomeName")`
- **ctor** `error("BiomeName exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading BiomeName")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.zoneName != null)`
- **ctor** `if(this.biomeName != null)`
- **ctor** `if(zoneNameOffset < 0)`
- **ctor** `if(zoneNameLen < 0)`
- **ctor** `if(zoneNameLen > 4096000)`
- **ctor** `if(biomeNameOffset < 0)`
- **ctor** `if(biomeNameLen < 0)`
- **ctor** `if(biomeNameLen > 4096000)`
- **ctor** `if(obj instanceof BiomeData)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ZoneName", zoneNameLen)`
- **ctor** `negativeLength("BiomeName", biomeNameLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(zoneNameOffsetSlot, -1)`
- **ctor** `setIntLE(biomeNameOffsetSlot, -1)`
- **ctor** `stringSize(this.zoneName)`
- **ctor** `stringSize(this.biomeName)`
- **ctor** `stringTooLong("ZoneName", zoneNameLen, 4096000)`
- **ctor** `stringTooLong("BiomeName", biomeNameLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.zoneId)`
- **ctor** `writeIntLE(this.biomeColor)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.zoneName, 4096000)`
- **ctor** `writeVarString(buf, this.biomeName, 4096000)`

