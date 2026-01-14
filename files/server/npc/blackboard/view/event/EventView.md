# server/npc/blackboard/view/event/EventView.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/event/EventView.java`

## Types

### class `EventView`

```java
abstract class EventView extends IBlackboardView<ViewType>, EventType extends Enum<EventType>, NotificationType extends EventNotification> /* */ implements IBlackboardView<ViewType> /* */ implements IBlackboardView<ViewType> /* */
```

#### Fields

- `int count`
- `return count`
- `NotificationType>> entityMapsByEventType`
- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`  
  _protected_
- `EventRegistry eventRegistry`  
  _protected_
- `EventType[] eventTypes`  
  _final_
- `return false`
- `NotificationType reusableEventNotification`  
  _final_
- `boolean shutdown`  
  _protected_
- `World world`  
  _final_

#### Methods / Constructors

- **method** `void cleanup()`  
  _public_
- **ctor** `cleanup()`
- **method** `protected EventView(Class<EventType> type, EventType[] eventTypes, NotificationType reusableEventNotification, @Nonnull World world)`
- **ctor** `for(EventType eventType : this.eventTypes)`
- **ctor** `for(EventType type : this.eventTypes)`
- **ctor** `for(EventType eventType : this.eventTypes)`
- **method** `void forEach(@Nonnull IntObjectConsumer<EventType> setConsumer, @Nonnull Consumer<Ref<EntityStore>> npcConsumer)`  
  _public_
- **ctor** `forEach(setConsumer, npcConsumer)`
- **ctor** `getEntityStoreRegistry()`
- **method** `int getSetCount()`  
  _public_
- **ctor** `getSetCount()`
- **ctor** `if(this.eventRegistry != null)`
- **method** `boolean isOutdated(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEvent(int senderTypeId, double x, double y, double z, Ref<EntityStore> initiator, Ref<EntityStore> skip, @Nonnull ComponentAccessor<EntityStore> componentAccessor, EventType type)`  
  _protected_
- **method** `void onWorldRemoved()`  
  _public_
- **ctor** `relayEvent(senderTypeId, this.reusableEventNotification, skip, componentAccessor)`
- **ctor** `setInitiator(initiator)`
- **ctor** `setPosition(x, y, z)`
- **ctor** `shutdown()`

