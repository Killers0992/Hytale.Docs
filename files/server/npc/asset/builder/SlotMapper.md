# server/npc/asset/builder/SlotMapper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/SlotMapper.java`

## Types

### class `SlotMapper`

```java
public class SlotMapper
```

#### Fields

- `Object2IntMap<String> mappings`  
  _final_
- `Int2ObjectMap<String> nameMap`  
  _final_
- `int nextSlot`  
  _private_
- `int NO_SLOT`  
  _final_
- `return null`
- `int slot`
- `return slot`

#### Methods / Constructors

- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `getInt(name)`
- **method** `Int2ObjectMap<String> getNameMap()`  
  _public_
- **method** `int getSlot(String name)`  
  _public_
- **method** `Object2IntMap<String> getSlotMappings()`  
  _public_
- **ctor** `if(slot == Integer.MIN_VALUE)`
- **method** `new Object2IntOpenHashMap()`
- **ctor** `put(name, slot)`
- **ctor** `put(slot, name)`
- **ctor** `size()`
- **method** `int slotCount()`  
  _public_
- **method** `public SlotMapper()`
- **method** `public SlotMapper(boolean trackNames)`
- **ctor** `this(false)`

