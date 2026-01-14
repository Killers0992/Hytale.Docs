# event/EventBusRegistry$EventConsumerMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/event/EventBusRegistry$EventConsumerMap.java`

## Types

### class `EventConsumerMap`

```java
abstract class EventConsumerMap extends IBaseEvent, ConsumerType extends EventBusRegistry.EventConsumer, ReturnType> /* */ implements IEventDispatcher<EventType, ReturnType> /* */ implements IEventDispatcher<EventType, ReturnType> /* */
```

#### Fields

- `short[] currentPriorities`
- `short[] currentPriorities`
- `short[] EMPTY_SHORT_ARRAY`  
  _final_
- `int index`
- `int index`
- `int insertionPoint`
- `Short2ObjectConcurrentHashMap<List<ConsumerType>> map`  
  _final_
- `int newLength`
- `int newLength`
- `short[] newPriorities`
- `short[] newPriorities`
- `return null`
- `return obj`
- `AtomicReference<short[]> prioritiesRef`  
  _final_
- `short priority`
- `short priority`
- `boolean[] wasPriorityAdded`
- `boolean[] wasRemoved`

#### Methods / Constructors

- **method** `void add(@Nonnull ConsumerType eventConsumer)`  
  _public_
- **ctor** `add(eventConsumer)`
- **ctor** `addPriority(priority)`
- **method** `void addPriority(short priority)`  
  _private_
- **ctor** `arraycopy(currentPriorities, 0, newPriorities, 0, insertionPoint)`
- **ctor** `arraycopy(currentPriorities, insertionPoint, newPriorities, insertionPoint + 1, currentPriorities.length - insertionPoint)`
- **ctor** `arraycopy(currentPriorities, 0, newPriorities, 0, index)`
- **ctor** `arraycopy(currentPriorities, index + 1, newPriorities, index, newLength - index)`
- **ctor** `binarySearch(currentPriorities, priority)`
- **ctor** `binarySearch(currentPriorities, priority)`
- **ctor** `computeIfAbsent(priority, s -> { /* */ wasPriorityAdded[0] = true; /* */ return new CopyOnWriteArrayList()`
- **ctor** `get()`
- **method** `List<ConsumerType> get(short priority)`  
  _public_
- **ctor** `get(priority)`
- **ctor** `get()`
- **ctor** `get()`
- **method** `short[] getPriorities()`  
  _public_
- **ctor** `getPriority()`
- **ctor** `getPriority()`
- **ctor** `if(index < 0)`
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **method** `boolean remove(@Nonnull ConsumerType consumer)`  
  _public_
- **ctor** `remove(consumer)`
- **ctor** `removePriority(priority)`
- **method** `void removePriority(short priority)`  
  _private_
- **method** `new Short2ObjectConcurrentHashMap(true, -32768)`

