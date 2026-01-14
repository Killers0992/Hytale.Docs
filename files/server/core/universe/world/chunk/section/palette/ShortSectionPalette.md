# server/core/universe/world/chunk/section/palette/ShortSectionPalette.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/palette/ShortSectionPalette.java`

## Types

### class `ShortSectionPalette`

```java
public class ShortSectionPalette extends AbstractShortSectionPalette /* */
```

#### Fields

- `int DEMOTE_SIZE`  
  _final_
- `Byte2IntMap.Entry entry`
- `int external`
- `int i`
- `Int2ShortOpenHashMap int2ShortOpenHashMap`
- `short internal`
- `int KEY_MASK`  
  _final_
- `int MAX_SIZE`  
  _final_
- `ObjectIterator<Byte2IntMap.Entry> objectIterator`
- `Short2IntOpenHashMap short2IntOpenHashMap`
- `Short2ShortOpenHashMap short2ShortOpenHashMap`
- `short[] shortBlocks`
- `BitSet shortInternalIdSet`

#### Methods / Constructors

- **method** `ByteSectionPalette demote()`  
  _public_
- **ctor** `for(int i = 0; i < 32768; i++)`
- **method** `ShortSectionPalette fromBytePalette(@Nonnull ByteSectionPalette section)`  
  _static_
- **ctor** `fromShortPalette(this)`
- **method** `short get0(int idx)`  
  _protected_
- **ctor** `getIntValue()`
- **method** `PaletteType getPaletteType()`  
  _public_
- **ctor** `hasNext()`
- **method** `new Int2ShortOpenHashMap()`
- **method** `boolean isValidInternalId(int internalId)`  
  _protected_
- **ctor** `iterator()`
- **ctor** `next()`
- **method** `ISectionPalette promote()`  
  _public_
- **ctor** `put(internal, external)`
- **ctor** `put(external, internal)`
- **ctor** `set(internal)`
- **method** `void set0(int idx, short s)`  
  _protected_
- **method** `new Short2IntOpenHashMap()`
- **method** `new Short2ShortOpenHashMap()`
- **method** `public ShortSectionPalette()`
- **method** `public ShortSectionPalette(Int2ShortMap externalToInternal, Short2IntMap internalToExternal, BitSet internalIdSet, Short2ShortMap internalIdCount, short[] blocks)`
- **method** `public ShortSectionPalette(@Nonnull int[] data, int[] unique, int count)`
- **method** `boolean shouldDemote()`  
  _public_
- **ctor** `super(new short[32768])`
- **ctor** `super(externalToInternal, internalToExternal, internalIdSet, internalIdCount, blocks)`
- **ctor** `super(new short[32768], data, unique, count)`
- **method** `new UnsupportedOperationException("Short palette cannot be promoted.")`

