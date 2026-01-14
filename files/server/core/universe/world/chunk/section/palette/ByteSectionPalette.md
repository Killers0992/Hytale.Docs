# server/core/universe/world/chunk/section/palette/ByteSectionPalette.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/palette/ByteSectionPalette.java`

## Types

### class `ByteSectionPalette`

```java
public class ByteSectionPalette extends AbstractByteSectionPalette /* */
```

#### Fields

- `byte byteInternalId`
- `ByteSectionPalette byteSection`
- `return byteSection`
- `ByteSectionPalette byteSection`
- `return byteSection`
- `int DEMOTE_SIZE`  
  _final_
- `Short2IntMap.Entry entry`
- `int externalId`
- `int i`
- `int i`
- `short internalId`
- `int KEY_MASK`  
  _final_
- `int MAX_SIZE`  
  _final_
- `byte newInternalId`
- `ObjectIterator<Short2IntMap.Entry> objectIterator`
- `short oldInternalId`
- `Short2ByteOpenHashMap short2ByteOpenHashMap`

#### Methods / Constructors

- **method** `public ByteSectionPalette()`
- **method** `public ByteSectionPalette(Int2ByteMap externalToInternal, Byte2IntMap internalToExternal, BitSet internalIdSet, Byte2ShortMap internalIdCount, byte[] blocks)`
- **method** `public ByteSectionPalette(@Nonnull int[] data, int[] unique, int count)`
- **method** `new ByteSectionPalette()`
- **method** `new ByteSectionPalette()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `copyValues(section.internalIdSet, byteSection.internalIdSet)`
- **method** `HalfByteSectionPalette demote()`  
  _public_
- **ctor** `for(int i = 0; i < byteSection.blocks.length; i++)`
- **ctor** `for(int i = 0; i < 32768; i++)`
- **ctor** `fromBytePalette(this)`
- **ctor** `fromBytePalette(this)`
- **method** `ByteSectionPalette fromHalfBytePalette(@Nonnull HalfByteSectionPalette section)`  
  _static_
- **method** `ByteSectionPalette fromShortPalette(@Nonnull ShortSectionPalette section)`  
  _static_
- **ctor** `get(internalId)`
- **method** `byte get0(int idx)`  
  _protected_
- **ctor** `get0(i)`
- **ctor** `getIntValue()`
- **method** `PaletteType getPaletteType()`  
  _public_
- **ctor** `getShortKey()`
- **ctor** `hasNext()`
- **method** `boolean isValidInternalId(int internalId)`  
  _protected_
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `nextClearBit(0)`
- **method** `ShortSectionPalette promote()`  
  _public_
- **ctor** `put(oldInternalId, newInternalId)`
- **ctor** `put(newInternalId, externalId)`
- **ctor** `put(externalId, newInternalId)`
- **method** `void set0(int idx, byte b)`  
  _protected_
- **method** `new Short2ByteOpenHashMap()`
- **method** `boolean shouldDemote()`  
  _public_
- **method** `int sUnsignedInternalId(byte internalId)`  
  _static_
- **ctor** `super(new byte[32768])`
- **ctor** `super(externalToInternal, internalToExternal, internalIdSet, internalIdCount, blocks)`
- **ctor** `super(new byte[32768], data, unique, count)`
- **method** `int unsignedInternalId(byte internalId)`  
  _protected_

