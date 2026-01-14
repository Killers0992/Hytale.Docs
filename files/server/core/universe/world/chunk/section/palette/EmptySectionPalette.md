# server/core/universe/world/chunk/section/palette/EmptySectionPalette.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/palette/EmptySectionPalette.java`

## Types

### class `EmptySectionPalette`

```java
public class EmptySectionPalette implements ISectionPalette /* */
```

#### Fields

- `int EMPTY_ID`  
  _final_
- `return false`
- `int i`
- `EmptySectionPalette INSTANCE`  
  _final_
- `Int2ShortOpenHashMap int2ShortOpenHashMap`
- `IntOpenHashSet intOpenHashSet`

#### Methods / Constructors

- **ctor** `accept(0)`
- **ctor** `accept(i)`
- **ctor** `add(0)`
- **method** `boolean contains(int id)`  
  _public_
- **ctor** `contains(0)`
- **method** `boolean containsAny(@Nonnull IntList ids)`  
  _public_
- **method** `int count()`  
  _public_
- **method** `int count(int id)`  
  _public_
- **method** `ISectionPalette demote()`  
  _public_
- **method** `void deserialize(ToIntFunction<ByteBuf> deserializer, ByteBuf buf, int version)`  
  _public_
- **method** `new EmptySectionPalette()`
- **method** `void find(@Nonnull IntList ids, IntSet internalIdHolder, @Nonnull IntConsumer indexConsumer)`  
  _public_
- **method** `void forEachValue(@Nonnull IntConsumer consumer)`  
  _public_
- **method** `int get(int index)`  
  _public_
- **method** `PaletteType getPaletteType()`  
  _public_
- **method** `new HalfByteSectionPalette()`
- **method** `new Int2ShortOpenHashMap()`
- **method** `new IntOpenHashSet()`
- **method** `boolean isSolid(int id)`  
  _public_
- **method** `ISectionPalette promote()`  
  _public_
- **ctor** `put(0, -32768)`
- **ctor** `return(id == 0)`
- **ctor** `return(id == 0)`
- **method** `void serialize(ISectionPalette.KeySerializer keySerializer, ByteBuf buf)`  
  _public_
- **method** `void serializeForPacket(ByteBuf buf)`  
  _public_
- **method** `ISectionPalette.SetResult set(int index, int id)`  
  _public_
- **method** `boolean shouldDemote()`  
  _public_
- **method** `new UnsupportedOperationException("Cannot demote empty chunk section!")`
- **method** `Int2ShortMap valueCounts()`  
  _public_
- **method** `IntSet values()`  
  _public_

