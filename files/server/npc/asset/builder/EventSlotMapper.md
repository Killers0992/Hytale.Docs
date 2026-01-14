# server/npc/asset/builder/EventSlotMapper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/EventSlotMapper.java`

## Types

### class `EventSlotMapper`

```java
public class EventSlotMapper extends Enum<EventType>>
```

#### Fields

- `double currentRange`
- `IntSet> eventSets`
- `Int2IntMap> eventSlotMappings`
- `Int2DoubleMap eventSlotRanges`  
  _final_
- `int nextEventSlot`  
  _private_
- `int slot`
- `return slot`
- `Int2IntMap typeSlots`

#### Methods / Constructors

- **ctor** `add(set)`
- **ctor** `computeIfAbsent(type, k -> { /* */ Int2IntOpenHashMap m = new Int2IntOpenHashMap()`
- **ctor** `defaultReturnValue(-2147483648)`
- **method** `public EventSlotMapper(Class<EventType> classType, EventType[] types)`
- **ctor** `get(set)`
- **method** `IntSet> getEventSets()`
- **method** `int getEventSlot(EventType type, int set, double maxRange)`  
  _public_
- **method** `int getEventSlotCount()`  
  _public_
- **method** `Int2IntMap> getEventSlotMappings()`
- **method** `Int2DoubleMap getEventSlotRanges()`  
  _public_
- **ctor** `getOrDefault(slot, Double.MIN_VALUE)`
- **ctor** `if(slot == Integer.MIN_VALUE)`
- **ctor** `if(currentRange == Double.MIN_VALUE || currentRange < maxRange)`
- **method** `new Int2DoubleOpenHashMap()`
- **ctor** `put(set, slot)`
- **ctor** `put(slot, maxRange)`

