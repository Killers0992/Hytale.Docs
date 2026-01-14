# event/EventBusRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/event/EventBusRegistry.java`

## Types

### class `EventBusRegistry`

```java
abstract class EventBusRegistry extends IBaseEvent<KeyType>, ConsumerMapType extends EventBusRegistry.EventConsumerMap<EventType, ?, ?>> /* */
```

#### Fields

- `AtomicInteger consumerIndex`  
  _final_
- `String consumerString`  
  _final_
- `short[] currentPriorities`
- `short[] currentPriorities`
- `short[] EMPTY_SHORT_ARRAY`  
  _final_
- `Class<EventType> eventClass`  
  _final_
- `ConsumerMapType global`  
  _final_
- `int index`  
  _final_
- `int index`
- `int index`
- `int insertionPoint`
- `HytaleLogger logger`  
  _final_
- `ConsumerMapType> map`
- `Short2ObjectConcurrentHashMap<List<ConsumerType>> map`  
  _final_
- `int newLength`
- `int newLength`
- `short[] newPriorities`
- `short[] newPriorities`
- `return null`
- `Object NULL`  
  _final_
- `return obj`
- `AtomicReference<short[]> prioritiesRef`  
  _final_
- `short priority`  
  _final_
- `short priority`
- `short priority`
- `boolean shutdown`  
  _protected_
- `boolean timeEvents`  
  _protected_
- `Metric timer`  
  _final_
- `ConsumerMapType unhandled`  
  _final_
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
- **method** `new AtomicInteger()`
- **ctor** `binarySearch(currentPriorities, priority)`
- **ctor** `binarySearch(currentPriorities, priority)`
- **ctor** `clear()`
- **ctor** `computeIfAbsent(priority, s -> { /* */ wasPriorityAdded[0] = true; /* */ return new CopyOnWriteArrayList()`
- **method** `?> dispatchFor(KeyType paramKeyType)`
- **method** `public EventBusRegistry(@Nonnull HytaleLogger logger, @Nonnull Class<EventType> eventClass, @Nonnull ConsumerMapType global, @Nonnull ConsumerMapType unhandled)`
- **method** `public EventConsumer(short priority, @Nonnull String consumerString)`
- **ctor** `get()`
- **method** `List<ConsumerType> get(short priority)`  
  _public_
- **ctor** `get(priority)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `getAndIncrement()`
- **method** `String getConsumerString()`  
  _public_
- **method** `Class<EventType> getEventClass()`  
  _public_
- **method** `int getIndex()`  
  _public_
- **method** `short[] getPriorities()`  
  _public_
- **method** `short getPriority()`  
  _public_
- **ctor** `getPriority()`
- **ctor** `getPriority()`
- **method** `Metric getTimer()`  
  _public_
- **ctor** `if(index < 0)`
- **method** `boolean isAlive()`  
  _public_
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **method** `boolean isTimeEvents()`  
  _public_
- **method** `new Metric()`
- **method** `new Object()`
- **method** `EventType> register(short paramShort, @Nullable KeyType paramKeyType, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> registerGlobal(short paramShort, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> registerUnhandled(short paramShort, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `boolean remove(@Nonnull ConsumerType consumer)`  
  _public_
- **ctor** `remove(consumer)`
- **ctor** `removePriority(priority)`
- **method** `void removePriority(short priority)`  
  _private_
- **method** `void setTimeEvents(boolean timeEvents)`  
  _public_
- **method** `new Short2ObjectConcurrentHashMap(true, -32768)`
- **method** `void shutdown()`  
  _public_
- **method** `String toString()`  
  _public_

### class `EventConsumer`

```java
abstract class EventConsumer
```

#### Fields

- `AtomicInteger consumerIndex`  
  _final_
- `String consumerString`  
  _final_
- `int index`  
  _final_
- `short priority`  
  _final_
- `Metric timer`  
  _final_

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **method** `public EventConsumer(short priority, @Nonnull String consumerString)`
- **ctor** `getAndIncrement()`
- **method** `String getConsumerString()`  
  _public_
- **method** `int getIndex()`  
  _public_
- **method** `short getPriority()`  
  _public_
- **method** `Metric getTimer()`  
  _public_
- **method** `new Metric()`
- **method** `String toString()`  
  _public_

### class `EventConsumerMap`

```java
abstract class EventConsumerMap extends IBaseEvent, ConsumerType extends EventConsumer, ReturnType> /* */ implements IEventDispatcher<EventType, ReturnType> /* */ implements IEventDispatcher<EventType, ReturnType> /* */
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

