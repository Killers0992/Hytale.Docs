# server/core/universe/world/chunk/section/ChunkLightDataBuilder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/ChunkLightDataBuilder.java`

## Types

### class `ChunkLightDataBuilder`

```java
public class ChunkLightDataBuilder extends ChunkLightData /* */
```

#### Fields

- `ByteBuf buffer`
- `byte[] bytes`
- `int current`
- `int currentCapacity`
- `BitSet currentSegments`  
  _protected_
- `short currentValue`
- `int currentValueMasked`
- `boolean DEBUG`  
  _static_
- `int from`
- `int headerLocation`
- `int i`
- `int i`
- `byte i`
- `int i`
- `int innerIndex`
- `Res INSTANCE`  
  _final_
- `int j`
- `int j`
- `int j`
- `int j`
- `int loc`
- `int mask`
- `int mask`
- `int mask`
- `int newCap`
- `int newSegmentIndex`
- `int newSegmentIndex`
- `return newSegmentIndex`
- `int nextSegmentIndex`
- `return null`
- `return null`
- `return null`
- `return null`
- `Res out`
- `StringBuffer out`
- `int position`
- `short s`
- `short s`
- `int s`
- `String segment`  
  _final_
- `return segmentIndex`
- `byte sky`
- `int toPosition`
- `int val`
- `int val`

#### Methods / Constructors

- **ctor** `append('\n')`
- **ctor** `append(s)`
- **ctor** `append('\n')`
- **method** `new BitSet()`
- **method** `new BitSet()`
- **ctor** `buffer(2176)`
- **method** `ChunkLightData build()`  
  _public_
- **ctor** `capacity()`
- **ctor** `capacity(newCap)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable t)`
- **method** `new ChunkLightData(null, this.changeId)`
- **method** `new ChunkLightData(buffer, this.changeId)`
- **method** `public ChunkLightDataBuilder(short changeId)`
- **method** `public ChunkLightDataBuilder(@Nonnull ChunkLightData lightData, short changeId)`
- **ctor** `clear(currentValueMasked)`
- **ctor** `ensureWritable(17)`
- **ctor** `findSegments(this.light, 0, this.currentSegments)`
- **method** `void findSegments(@Nonnull ByteBuf light, int position, @Nonnull BitSet currentSegments)`  
  _static_
- **ctor** `findSegments(light, val, currentSegments)`
- **ctor** `for(int i = 0; i < 8; i++)`
- **ctor** `for(int i = 0; i < 8; i++)`
- **ctor** `for(int j = 0; j < 8; j++)`
- **ctor** `for(int j = 0; j < 8; j++)`
- **ctor** `for(int j = 0; j < 8; j++)`
- **ctor** `for(int j = 0; j < 8; j++)`
- **ctor** `getByte(position * 17)`
- **ctor** `getByte(position * 17)`
- **ctor** `getByte(headerLocation)`
- **ctor** `getByte(pointer * 17)`
- **ctor** `getBytes(headerLocation, bytes, 0, bytes.length)`
- **ctor** `getLight(index, 3)`
- **ctor** `getLightRaw(index)`
- **ctor** `getShort(position)`
- **ctor** `getShort(j * 2 + headerLocation + 1)`
- **ctor** `getShort(j * 2 + headerLocation + 1)`
- **ctor** `getUnsignedShort(position * 17 + i * 2 + 1)`
- **ctor** `getUnsignedShort(position * 17 + i * 2 + 1)`
- **ctor** `getUnsignedShort(loc)`
- **ctor** `growSegment(local, currentSegments, currentValue)`
- **method** `int growSegment(@Nonnull ByteBuf local, @Nonnull BitSet currentSegments, short val)`  
  _static_
- **ctor** `if(this.light != null)`
- **ctor** `if(this.light == null)`
- **ctor** `if(this.currentSegments == null)`
- **ctor** `if(depth == 12)`
- **ctor** `if(i == 0)`
- **ctor** `if(s != value)`
- **method** `else if(value != currentValue)`
- **ctor** `if(depth > 12)`
- **ctor** `if(depth == 12)`
- **ctor** `if(DEBUG)`
- **ctor** `if(s != value)`
- **ctor** `if(out != null)`
- **method** `new IllegalArgumentException("ChunkLightDataBuilder light data isn't compacted so we can't read this cleanly atm")`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException("Index " + index + " is outside of the bounds!")`
- **ctor** `nextClearBit(0)`
- **method** `return octreeToString(this.light)`
- **method** `String octreeToString(@Nonnull ByteBuf buffer)`  
  _static_
- **ctor** `octreeToString(buffer, 0, out, 0)`
- **method** `void octreeToString(@Nonnull ByteBuf buffer, int pointer, @Nonnull StringBuffer out, int recursion)`  
  _static_
- **ctor** `octreeToString(buffer, s, out, recursion + 1)`
- **method** `new Res(null)`
- **method** `private Res(String segment)`
- **method** `new RuntimeException("Discovered branch at deepest point in octree! Mask " + i + " innerIndex " + innerIndex + " depth " + depth + " setValue " + value + " currentValue " + currentValue + " at index " + index + " pointer " + pointer)`
- **ctor** `serializeOctree(buffer, 0, 0)`
- **method** `int serializeOctree(@Nonnull ByteBuf to, int position, int segmentIndex)`  
  _private_
- **ctor** `serializeOctree(to, from, nextSegmentIndex)`
- **ctor** `set(0)`
- **ctor** `set(val)`
- **ctor** `set(0)`
- **ctor** `set(newSegmentIndex)`
- **method** `void setBlockLight(int x, int y, int z, byte red, byte green, byte blue)`  
  _public_
- **method** `void setBlockLight(int index, byte red, byte green, byte blue)`  
  _public_
- **ctor** `setByte(toPosition * 17, mask)`
- **ctor** `setByte(headerLocation, i)`
- **ctor** `setByte(headerLocation, i)`
- **ctor** `setByte(newSegmentIndex * 17, 0)`
- **ctor** `setLight(index, 3, light)`
- **method** `void setLight(int index, int channel, byte value)`  
  _public_
- **method** `void setLightRaw(int index, short value)`  
  _public_
- **ctor** `setShort(toPosition * 17 + i * 2 + 1, val)`
- **ctor** `setShort(position, value)`
- **ctor** `setShort(position, value)`
- **ctor** `setShort(position, newSegmentIndex)`
- **ctor** `setShort(newSegmentIndex * 17 + j * 2 + 1, val)`
- **method** `void setSkyLight(int x, int y, int z, byte light)`  
  _public_
- **method** `void setSkyLight(int index, byte light)`  
  _public_
- **ctor** `setTraverse(this.light, this.currentSegments, index, 0, 0, value)`
- **method** `Res setTraverse(@Nonnull ByteBuf local, @Nonnull BitSet currentSegments, int index, int pointer, int depth, short value)`  
  _static_
- **method** `when setTraverse(" + index + ", " + pointer + ", " + depth + ", " + value + ")`
- **ctor** `setTraverse(local, currentSegments, index, newSegmentIndex, depth + 3, value)`
- **method** `new StringBuffer()`
- **ctor** `super(null, changeId)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `String toStringOctree()`  
  _public_
- **ctor** `writerIndex(17)`

### class `Res`

```java
static class Res
```

#### Fields

- `Res INSTANCE`  
  _final_
- `String segment`  
  _final_

#### Methods / Constructors

- **method** `new Res(null)`
- **method** `private Res(String segment)`
- **method** `String toString()`  
  _public_

