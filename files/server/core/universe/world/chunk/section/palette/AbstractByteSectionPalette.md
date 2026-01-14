# server/core/universe/world/chunk/section/palette/AbstractByteSectionPalette.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/palette/AbstractByteSectionPalette.java`

## Types

### class `AbstractByteSectionPalette`

```java
abstract class AbstractByteSectionPalette implements ISectionPalette
```

#### Fields

- `byte b`
- `byte b`
- `int blockCount`
- `< blockCount`
- `int blockId`
- `byte[] blocks`  
  _final_
- `Byte2ByteOpenHashMap byte2ByteOpenHashMap`
- `< count`
- `short count`
- `short count`
- `Byte2ShortMap.Entry entry`
- `Byte2IntMap.Entry entry`
- `Byte2IntMap.Entry entry`
- `byte existingInternalId`
- `int externalId`
- `int externalId`
- `int externalId`
- `int externalId`
- `int externalId`
- `Int2ByteMap externalToInternal`  
  _final_
- `return false`
- `return false`
- `int i`
- `int i`
- `int i`
- `int id`
- `int index`
- `Int2ShortOpenHashMap int2ShortOpenHashMap`
- `byte internal`
- `int internalId`
- `byte internalId`
- `byte internalId`
- `byte internalId`
- `byte internalId`
- `byte internalId`
- `byte internalId`
- `Byte2ShortMap internalIdCount`  
  _final_
- `Byte2ByteMap internalIdRemapping`
- `BitSet internalIdSet`  
  _final_
- `Byte2IntMap internalToExternal`  
  _final_
- `byte newInternalId`
- `int nextInternalId`
- `ObjectIterator<Byte2ShortMap.Entry> objectIterator`
- `ObjectIterator<Byte2IntMap.Entry> objectIterator`
- `ObjectIterator<Byte2IntMap.Entry> objectIterator`
- `short oldCount`
- `byte oldInternalId`
- `byte oldInternalId`
- `boolean removed`
- `return true`
- `return true`
- `byte type`

#### Methods / Constructors

- **method** `protected AbstractByteSectionPalette(byte[] blocks)`
- **method** `public AbstractByteSectionPalette(byte[] blocks, @Nonnull int[] data, int[] unique, int count)`
- **method** `protected AbstractByteSectionPalette(Int2ByteMap externalToInternal, Byte2IntMap internalToExternal, BitSet internalIdSet, Byte2ShortMap internalIdCount, byte[] blocks)`
- **ctor** `accept(i)`
- **ctor** `add(internal)`
- **ctor** `applyAsInt(buf)`
- **method** `new Byte2ByteOpenHashMap()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `boolean contains(int id)`  
  _public_
- **method** `boolean containsAny(@Nonnull IntList ids)`  
  _public_
- **ctor** `containsKey(id)`
- **method** `int count()`  
  _public_
- **method** `int count(int id)`  
  _public_
- **ctor** `createBlockId(newInternalId, id)`
- **method** `void createBlockId(byte internalId, int blockId)`  
  _private_
- **ctor** `decrementBlockCount(oldInternalId)`
- **ctor** `decrementBlockCount(oldInternalId)`
- **method** `boolean decrementBlockCount(byte internalId)`  
  _private_
- **method** `void deserialize(@Nonnull ToIntFunction<ByteBuf> deserializer, @Nonnull ByteBuf buf, int version)`  
  _public_
- **method** `void find(@Nonnull IntList ids, @Nonnull IntSet internalIdHolder, @Nonnull IntConsumer indexConsumer)`  
  _public_
- **ctor** `for(int internalId = 0; internalId < count; internalId++)`
- **ctor** `for(int index = 0; index < data.length; index++)`
- **ctor** `for(int i = 0; i < ids.size()`
- **ctor** `for(i = 0; i < blockCount; i++)`
- **ctor** `for(i = 0; i < 32768; i++)`
- **ctor** `for(i = 0; i < ids.size()`
- **ctor** `for(i = 0; i < 32768; i++)`
- **ctor** `forEach(consumer)`
- **method** `void forEachValue(IntConsumer consumer)`  
  _public_
- **ctor** `get(id)`
- **method** `int get(int index)`  
  _public_
- **ctor** `get(internalId)`
- **ctor** `get(id)`
- **ctor** `get(id)`
- **ctor** `get(internalId)`
- **ctor** `get(internalId)`
- **ctor** `get(internalId)`
- **ctor** `get(externalId)`
- **ctor** `get0(index)`
- **ctor** `get0(index)`
- **method** `byte get0(int paramInt)`  
  _abstract_
- **ctor** `get0(i)`
- **ctor** `get0(i)`
- **ctor** `getByteKey()`
- **ctor** `getByteKey()`
- **ctor** `getByteKey()`
- **ctor** `getIntValue()`
- **ctor** `getIntValue()`
- **ctor** `getShortValue()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(oldCount == 1)`
- **ctor** `if(byte2ByteOpenHashMap != null)`
- **ctor** `if(internal != Byte.MIN_VALUE)`
- **ctor** `incrementBlockCount(b)`
- **ctor** `incrementBlockCount(b)`
- **method** `void incrementBlockCount(byte internalId)`  
  _private_
- **method** `new Int2ShortOpenHashMap()`
- **method** `boolean isValidInternalId(int paramInt)`  
  _abstract_
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `mergeShort(existingInternalId, count, NumberUtil::sum)`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `nextClearBit(0)`
- **ctor** `nextInternalId(oldInternalId)`
- **method** `int nextInternalId(byte oldInternalId)`  
  _private_
- **ctor** `put(externalId, count)`
- **ctor** `put(internalId, blockId)`
- **ctor** `put(blockId, internalId)`
- **ctor** `put(internalId, existingInternalId)`
- **ctor** `put(externalId, internalId)`
- **ctor** `put(internalId, externalId)`
- **ctor** `put(internalId, count)`
- **ctor** `readByte()`
- **ctor** `readBytes(this.blocks)`
- **ctor** `readShort()`
- **ctor** `readShort()`
- **ctor** `remove(internalId)`
- **ctor** `remove(internalId)`
- **ctor** `remove(externalId)`
- **method** `void serialize(@Nonnull ISectionPalette.KeySerializer keySerializer, @Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf, externalId)`
- **method** `void serializeForPacket(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `set(0)`
- **method** `ISectionPalette.SetResult set(int index, int id)`  
  _public_
- **ctor** `set0(index, b)`
- **ctor** `set0(index, b)`
- **ctor** `set0(index, newInternalId)`
- **method** `void set0(int paramInt, byte paramByte)`  
  _abstract_
- **ctor** `size()`
- **method** `return unsignedInternalId(oldInternalId)`
- **method** `int unsignedInternalId(byte paramByte)`  
  _abstract_
- **method** `Int2ShortMap valueCounts()`  
  _public_
- **method** `IntSet values()`  
  _public_
- **ctor** `writeByte(internalId)`
- **ctor** `writeByte(internalId)`
- **ctor** `writeBytes(this.blocks)`
- **ctor** `writeBytes(this.blocks)`
- **ctor** `writeIntLE(externalId)`

