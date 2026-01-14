# server/core/universe/world/chunk/section/palette/HalfByteSectionPalette.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/palette/HalfByteSectionPalette.java`

## Types

### class `HalfByteSectionPalette`

```java
public class HalfByteSectionPalette extends AbstractByteSectionPalette /* */
```

#### Fields

- `Byte2ByteOpenHashMap byte2ByteOpenHashMap`
- `byte byteInternalId`
- `short count`
- `Byte2IntMap.Entry entry`
- `Byte2ShortMap.Entry entry`
- `int externalId`
- `HalfByteSectionPalette halfByteSection`
- `return halfByteSection`
- `int i`
- `byte internalId`
- `byte internalId`
- `int KEY_MASK`  
  _final_
- `int MAX_SIZE`  
  _final_
- `byte newInternalId`
- `byte newInternalId`
- `ObjectIterator<Byte2IntMap.Entry> objectIterator`
- `byte oldInternalId`

#### Methods / Constructors

- **method** `new Byte2ByteOpenHashMap()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `ISectionPalette demote()`  
  _public_
- **ctor** `for(int i = 0; i < section.blocks.length; i++)`
- **method** `HalfByteSectionPalette fromBytePalette(@Nonnull ByteSectionPalette section)`  
  _static_
- **ctor** `fromHalfBytePalette(this)`
- **ctor** `get(internalId)`
- **ctor** `get(internalId)`
- **method** `byte get0(int idx)`  
  _protected_
- **ctor** `getByteKey()`
- **ctor** `getByteKey()`
- **ctor** `getIntValue()`
- **ctor** `getNibble(this.blocks, idx)`
- **method** `PaletteType getPaletteType()`  
  _public_
- **ctor** `getShortValue()`
- **method** `public HalfByteSectionPalette()`
- **method** `public HalfByteSectionPalette(Int2ByteMap externalToInternal, Byte2IntMap internalToExternal, BitSet internalIdSet, Byte2ShortMap internalIdCount, byte[] blocks)`
- **method** `public HalfByteSectionPalette(@Nonnull int[] data, int[] unique, int count)`
- **method** `new HalfByteSectionPalette()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **method** `return isSolid(0)`
- **method** `boolean isValidInternalId(int internalId)`  
  _protected_
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `nextClearBit(0)`
- **method** `ByteSectionPalette promote()`  
  _public_
- **ctor** `put(oldInternalId, newInternalId)`
- **ctor** `put(newInternalId, externalId)`
- **ctor** `put(externalId, newInternalId)`
- **ctor** `put(newInternalId, count)`
- **method** `void set0(int idx, byte b)`  
  _protected_
- **ctor** `set0(i, byteInternalId)`
- **ctor** `setNibble(this.blocks, idx, b)`
- **method** `boolean shouldDemote()`  
  _public_
- **method** `int sUnsignedInternalId(byte internalId)`  
  _static_
- **ctor** `super(new byte[16384])`
- **ctor** `super(externalToInternal, internalToExternal, internalIdSet, internalIdCount, blocks)`
- **ctor** `super(new byte[16384], data, unique, count)`
- **method** `int unsignedInternalId(byte internalId)`  
  _protected_

