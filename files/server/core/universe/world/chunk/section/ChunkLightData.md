# server/core/universe/world/chunk/section/ChunkLightData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/ChunkLightData.java`

## Types

### class `ChunkLightData`

```java
public class ChunkLightData
```

#### Fields

- `int after`
- `byte b`
- `int before`
- `int BITS_PER_CHANNEL`  
  _final_
- `int BLUE_CHANNEL`  
  _final_
- `int BLUE_CHANNEL_BIT`  
  _final_
- `ByteBuf buffer`
- `short changeId`  
  _final_
- `short changeId`
- `int CHANNEL_COUNT`  
  _final_
- `int CHANNEL_MASK`  
  _final_
- `ChunkLightData chunkLightData`
- `return chunkLightData`
- `int DEPTH_MAGIC`  
  _final_
- `ChunkLightData EMPTY`  
  _final_
- `int estSize`
- `ByteBuf from`
- `byte g`
- `int GREEN_CHANNEL`  
  _final_
- `int GREEN_CHANNEL_BIT`  
  _final_
- `boolean hasLight`
- `boolean hasLight`
- `boolean hasLight`
- `int i`
- `int i`
- `int i`
- `int INITIAL_CAPACITY`  
  _final_
- `int innerIndex`
- `int length`
- `ByteBuf light`
- `int loc`
- `byte mask`
- `int mask`
- `int mask`
- `int mask`
- `byte MAX_VALUE`  
  _final_
- `int nextSegmentIndex`
- `int position`
- `byte r`
- `int RED_CHANNEL`  
  _final_
- `int RED_CHANNEL_BIT`  
  _final_
- `int result`
- `int RGB_MASK`  
  _final_
- `return segmentIndex`
- `int SIZE_MAGIC`  
  _final_
- `int SKY_CHANNEL`  
  _final_
- `int SKY_CHANNEL_BIT`  
  _final_
- `int TREE_MASK`  
  _final_
- `int TREE_SIZE`  
  _final_
- `int val`
- `int val`
- `int val`
- `short value`

#### Methods / Constructors

- **ctor** `buffer(estSize)`
- **ctor** `catch(Throwable t)`
- **method** `public ChunkLightData(ByteBuf light, short changeId)`
- **method** `new ChunkLightData(null, changeId)`
- **method** `short combineLightValues(byte red, byte green, byte blue, byte sky)`  
  _static_
- **method** `short combineLightValues(byte red, byte green, byte blue)`  
  _static_
- **method** `ChunkLightData deserialize(@Nonnull ByteBuf buf, int version)`  
  _static_
- **ctor** `deserializeOctree(from, buffer, 0, 0)`
- **method** `int deserializeOctree(@Nonnull ByteBuf from, @Nonnull ByteBuf to, int position, int segmentIndex)`  
  _static_
- **ctor** `deserializeOctree(from, to, val, nextSegmentIndex)`
- **ctor** `for(int i = 0; i < 8; i++)`
- **ctor** `for(int i = 0; i < 8; i++)`
- **ctor** `for(int i = 0; i < 8; i++)`
- **method** `short getBlockLight(int x, int y, int z)`  
  _public_
- **method** `short getBlockLight(int index)`  
  _public_
- **method** `byte getBlockLightIntensity(int x, int y, int z)`  
  _public_
- **method** `byte getBlockLightIntensity(int index)`  
  _public_
- **method** `byte getBlueBlockLight(int x, int y, int z)`  
  _public_
- **method** `byte getBlueBlockLight(int index)`  
  _public_
- **ctor** `getByte(position)`
- **ctor** `getByte(position * 17)`
- **ctor** `getByte(position * 17)`
- **method** `short getChangeId()`  
  _public_
- **method** `byte getGreenBlockLight(int x, int y, int z)`  
  _public_
- **method** `byte getGreenBlockLight(int index)`  
  _public_
- **method** `return getLight(index, 0)`
- **method** `return getLight(index, 1)`
- **method** `return getLight(index, 2)`
- **ctor** `getLight(index, 0)`
- **ctor** `getLight(index, 1)`
- **ctor** `getLight(index, 2)`
- **method** `return getLight(index, 3)`
- **method** `byte getLight(int index, int channel)`  
  _public_
- **ctor** `getLightRaw(index)`
- **method** `short getLightRaw(int x, int y, int z)`  
  _public_
- **method** `short getLightRaw(int index)`  
  _public_
- **method** `byte getLightValue(short value, int channel)`  
  _static_
- **method** `byte getRedBlockLight(int x, int y, int z)`  
  _public_
- **method** `byte getRedBlockLight(int index)`  
  _public_
- **method** `byte getSkyLight(int x, int y, int z)`  
  _public_
- **method** `byte getSkyLight(int index)`  
  _public_
- **method** `return getTraverse(this.light, index, 0, 0)`
- **method** `short getTraverse(@Nonnull ByteBuf local, int index, int pointer, int depth)`  
  _static_
- **method** `return getTraverse(local, index, result, depth + 3)`
- **ctor** `getUnsignedShort(loc)`
- **ctor** `getUnsignedShort(position * 17 + i * 2 + 1)`
- **ctor** `getUnsignedShort(position * 17 + i * 2 + 1)`
- **ctor** `if(hasLight)`
- **ctor** `if(hasLight)`
- **ctor** `if(hasLight)`
- **ctor** `if(this.light == null)`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException("Index " + index + " is outside of the bounds!")`
- **method** `String octreeToString()`  
  _public_
- **ctor** `octreeToString(this.light)`
- **ctor** `readBoolean()`
- **ctor** `readByte()`
- **ctor** `readInt()`
- **ctor** `readShort()`
- **ctor** `readShort()`
- **ctor** `readSlice(length)`
- **method** `new RuntimeException("Failed with " + index + ", " + pointer + ", " + depth + ". Result: " + result + " from " + loc, t)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `void serializeForPacket(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serializeOctree(buf, 0)`
- **method** `void serializeOctree(@Nonnull ByteBuf buf, int position)`  
  _private_
- **ctor** `serializeOctree(buf, val)`
- **ctor** `serializeOctreeForPacket(buf, 0)`
- **method** `void serializeOctreeForPacket(@Nonnull ByteBuf buf, int position)`  
  _private_
- **ctor** `serializeOctreeForPacket(buf, val)`
- **ctor** `setByte(position * 17, mask)`
- **ctor** `setShort(position * 17 + i * 2 + 1, val)`
- **ctor** `writeBoolean(hasLight)`
- **ctor** `writeBoolean(hasLight)`
- **ctor** `writeByte(mask)`
- **ctor** `writeByte(mask)`
- **ctor** `writeInt(0)`
- **ctor** `writeInt(after - before - 4)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex(before)`
- **ctor** `writerIndex(after)`
- **ctor** `writerIndex(17)`
- **ctor** `writeShort(this.changeId)`
- **ctor** `writeShort(val)`
- **ctor** `writeShortLE(val)`

