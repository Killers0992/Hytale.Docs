# server/core/universe/world/chunk/section/palette/AbstractShortSectionPalette.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/palette/AbstractShortSectionPalette.java`

## Types

### class `AbstractShortSectionPalette`

```java
abstract class AbstractShortSectionPalette implements ISectionPalette
```

#### Fields

- `int blockCount`
- `< blockCount`
- `int blockId`
- `short[] blocks`  
  _final_
- `< count`
- `short count`
- `short count`
- `Short2ShortMap.Entry entry`
- `Short2IntMap.Entry entry`
- `Short2IntMap.Entry entry`
- `short existingInternalId`
- `int externalId`
- `int externalId`
- `int externalId`
- `int externalId`
- `int externalId`
- `Int2ShortMap externalToInternal`  
  _final_
- `return false`
- `return false`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int id`
- `int index`
- `Int2ShortOpenHashMap int2ShortOpenHashMap`
- `short internal`
- `int internalId`
- `short internalId`
- `short internalId`
- `short internalId`
- `short internalId`
- `short internalId`
- `short internalId`
- `Short2ShortMap internalIdCount`  
  _final_
- `Short2ShortMap internalIdRemapping`
- `BitSet internalIdSet`  
  _final_
- `Short2IntMap internalToExternal`  
  _final_
- `short newInternalId`
- `int nextInternalId`
- `ObjectIterator<Short2ShortMap.Entry> objectIterator`
- `ObjectIterator<Short2IntMap.Entry> objectIterator`
- `ObjectIterator<Short2IntMap.Entry> objectIterator`
- `short oldCount`
- `short oldInternalId`
- `return oldInternalId`
- `short oldInternalId`
- `boolean removed`
- `short s`
- `short s`
- `Short2ShortOpenHashMap short2ShortOpenHashMap`
- `return true`
- `return true`
- `short type`

#### Methods / Constructors

- **method** `public AbstractShortSectionPalette(short[] blocks)`
- **method** `public AbstractShortSectionPalette(short[] blocks, @Nonnull int[] data, int[] unique, int count)`
- **method** `protected AbstractShortSectionPalette(Int2ShortMap externalToInternal, Short2IntMap internalToExternal, BitSet internalIdSet, Short2ShortMap internalIdCount, short[] blocks)`
- **ctor** `accept(i)`
- **ctor** `add(internal)`
- **ctor** `applyAsInt(buf)`
- **ctor** `clear(internalId)`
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
- **method** `void createBlockId(short internalId, int blockId)`  
  _private_
- **ctor** `decrementBlockCount(oldInternalId)`
- **ctor** `decrementBlockCount(oldInternalId)`
- **method** `boolean decrementBlockCount(short internalId)`  
  _private_
- **method** `void deserialize(@Nonnull ToIntFunction<ByteBuf> deserializer, @Nonnull ByteBuf buf, int version)`  
  _public_
- **method** `void find(@Nonnull IntList ids, @Nonnull IntSet internalIdHolder, @Nonnull IntConsumer indexConsumer)`  
  _public_
- **ctor** `for(int internalId = 0; internalId < count; internalId++)`
- **ctor** `for(int index = 0; index < data.length; index++)`
- **ctor** `for(int i = 0; i < ids.size()`
- **ctor** `for(int i = 0; i < this.blocks.length; i++)`
- **ctor** `for(int i = 0; i < this.blocks.length; i++)`
- **ctor** `for(i = 0; i < blockCount; i++)`
- **ctor** `for(i = 0; i < this.blocks.length; i++)`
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
- **method** `short get0(int paramInt)`  
  _abstract_
- **ctor** `get0(i)`
- **ctor** `get0(i)`
- **ctor** `getIntValue()`
- **ctor** `getIntValue()`
- **ctor** `getShortKey()`
- **ctor** `getShortKey()`
- **ctor** `getShortKey()`
- **ctor** `getShortValue()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(oldCount == 1)`
- **ctor** `if(short2ShortOpenHashMap != null)`
- **ctor** `if(internal != Short.MIN_VALUE)`
- **ctor** `incrementBlockCount(s)`
- **ctor** `incrementBlockCount(s)`
- **method** `void incrementBlockCount(short internalId)`  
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
- **method** `int nextInternalId(short oldInternalId)`  
  _private_
- **ctor** `put(externalId, count)`
- **ctor** `put(internalId, blockId)`
- **ctor** `put(blockId, internalId)`
- **ctor** `put(internalId, existingInternalId)`
- **ctor** `put(externalId, internalId)`
- **ctor** `put(internalId, externalId)`
- **ctor** `put(internalId, count)`
- **ctor** `readShort()`
- **ctor** `readShort()`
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
- **ctor** `set(internalId)`
- **method** `ISectionPalette.SetResult set(int index, int id)`  
  _public_
- **ctor** `set(internalId)`
- **ctor** `set(internalId)`
- **ctor** `set0(index, s)`
- **ctor** `set0(index, s)`
- **ctor** `set0(index, newInternalId)`
- **method** `void set0(int paramInt, short paramShort)`  
  _abstract_
- **method** `new Short2ShortOpenHashMap()`
- **ctor** `size()`
- **method** `Int2ShortMap valueCounts()`  
  _public_
- **method** `IntSet values()`  
  _public_
- **ctor** `writeIntLE(externalId)`
- **ctor** `writeShort(internalId & 0xFFFF)`
- **ctor** `writeShort(this.blocks[i])`
- **ctor** `writeShortLE(internalId & 0xFFFF)`
- **ctor** `writeShortLE(this.blocks[i])`

