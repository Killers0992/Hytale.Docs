# protocol/packets/worldmap/UpdateWorldMapSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/worldmap/UpdateWorldMapSettings.java`

## Types

### class `UpdateWorldMapSettings`

```java
public class UpdateWorldMapSettings implements Packet
```

#### Fields

- `boolean allowTeleportToCoordinates`  
  _public_
- `boolean allowTeleportToMarkers`  
  _public_
- `BiomeData> biomeDataMap`
- `int biomeDataMapCount`
- `< biomeDataMapCount`
- `int biomeDataMapCount`
- `< biomeDataMapCount`
- `int biomeDataMapSize`
- `UpdateWorldMapSettings copy`
- `return copy`
- `float defaultScale`  
  _public_
- `int dictLen`
- `< dictLen`
- `boolean enabled`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `short key`
- `BiomeData> m`
- `int MAX_SIZE`  
  _final_
- `float maxScale`  
  _public_
- `float minScale`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateWorldMapSettings obj`
- `return obj`
- `UpdateWorldMapSettings other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `BiomeData val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateWorldMapSettings clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateWorldMapSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("BiomeDataMap", biomeDataMapCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 16 bytes")`
- **ctor** `error("Invalid dictionary count for BiomeDataMap")`
- **ctor** `error("BiomeDataMap exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < biomeDataMapCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < biomeDataMapCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **method** `int getId()`  
  _public_
- **ctor** `getShortLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.biomeDataMap != null)`
- **ctor** `if(this.biomeDataMap != null)`
- **ctor** `if(biomeDataMapCount < 0)`
- **ctor** `if(biomeDataMapCount > 4096000)`
- **ctor** `if(this.biomeDataMap != null)`
- **ctor** `if(obj instanceof UpdateWorldMapSettings)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("BiomeDataMap", biomeDataMapCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(biomeDataMapCount)`
- **method** `public UpdateWorldMapSettings(boolean enabled, @Nullable Map<Short, BiomeData> biomeDataMap, boolean allowTeleportToCoordinates, boolean allowTeleportToMarkers, float defaultScale, float minScale, float maxScale)`
- **method** `public UpdateWorldMapSettings(@Nonnull UpdateWorldMapSettings other)`
- **method** `new UpdateWorldMapSettings()`
- **method** `new UpdateWorldMapSettings()`
- **method** `public UpdateWorldMapSettings()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.enabled ? 1 : 0)`
- **ctor** `writeByte(this.allowTeleportToCoordinates ? 1 : 0)`
- **ctor** `writeByte(this.allowTeleportToMarkers ? 1 : 0)`
- **ctor** `writeFloatLE(this.defaultScale)`
- **ctor** `writeFloatLE(this.minScale)`
- **ctor** `writeFloatLE(this.maxScale)`

