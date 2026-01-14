# server/npc/blackboard/view/event/EventTypeRegistration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/event/EventTypeRegistration.java`

## Types

### class `EventTypeRegistration`

```java
public class EventTypeRegistration extends Enum<EventType>, NotificationType
```

#### Fields

- `List<Ref<EntityStore>> entities`
- `List<Ref<EntityStore>> entities`
- `List<Ref<EntityStore>> entities`
- `Int2ObjectMap<List<Ref<EntityStore>>> entitiesBySet`  
  _final_
- `Ref<EntityStore> entity`
- `Ref<EntityStore> entity`
- `NotificationType> eventCallback`
- `BitSet eventSets`  
  _final_
- `int i`
- `Ref<EntityStore> initiator`
- `IntIterator it`
- `int j`
- `NPCEntity npc`
- `NPCEntity> NPC_COMPONENT_TYPE`
- `int set`
- `int set`
- `int set`
- `int set`
- `BiIntPredicate setTester`  
  _final_
- `EventType type`  
  _final_

#### Methods / Constructors

- **ctor** `accept(set, this.type)`
- **ctor** `accept(entity)`
- **ctor** `add(ref)`
- **method** `new BitSet()`
- **ctor** `cardinality()`
- **method** `void cleanup()`  
  _public_
- **ctor** `clear(set)`
- **method** `public EventTypeRegistration(EventType type, BiIntPredicate setTester, IEventCallback<EventType, NotificationType> eventCallback)`
- **ctor** `for(set = this.eventSets.nextSetBit(0)`
- **ctor** `for(int j = 0; j < entities.size()`
- **ctor** `for(int set = this.eventSets.nextSetBit(0)`
- **ctor** `for(int i = 0; i < entities.size()`
- **ctor** `for(int set = this.eventSets.nextSetBit(0)`
- **method** `void forEach(@Nonnull IntObjectConsumer<EventType> setConsumer, @Nonnull Consumer<Ref<EntityStore>> npcConsumer)`  
  _public_
- **ctor** `get(set)`
- **ctor** `get(j)`
- **ctor** `get(set)`
- **ctor** `get(i)`
- **ctor** `getComponent(entity, NPC_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getInitiator()`
- **ctor** `getOrDefault(set, null)`
- **method** `int getSetCount()`  
  _public_
- **ctor** `if(entities != null)`
- **ctor** `if(set == Integer.MAX_VALUE)`
- **ctor** `if(entities != null)`
- **ctor** `if(entities != null)`
- **method** `void initialiseEntity(Ref<EntityStore> ref, @Nonnull IntSet changeSets)`  
  _public_
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `iterator()`
- **ctor** `nextInt()`
- **ctor** `notify(npc, this.type, reusableEventNotification)`
- **method** `void relayEvent(int senderTypeId, @Nonnull NotificationType reusableEventNotification, Ref<EntityStore> skipEntityReference, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `set(set)`
- **ctor** `setSet(set)`

