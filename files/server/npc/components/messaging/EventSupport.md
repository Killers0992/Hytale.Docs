# server/npc/components/messaging/EventSupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/components/messaging/EventSupport.java`

## Types

### class `EventSupport`

```java
abstract class EventSupport extends Enum<EventType>, NotificationType extends EventNotification> /* */ extends MessageSupport /* */
```

#### Fields

- `double distanceSquared`
- `EventMessage event`
- `EventMessage event`
- `double EVENT_AGE`  
  _final_
- `return false`
- `int i`
- `int i`
- `Int2IntMap> messageIndices`
- `EventMessage[] messages`
- `EventMessage[] messageSlots`  
  _protected_
- `return null`
- `return null`
- `return null`
- `Vector3d parentEntityPosition`
- `Vector3d pos`
- `EventMessage slot`
- `int slotIdx`
- `Int2IntMap typeSlots`
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `clone()`
- **method** `void cloneTo(@Nonnull EventSupport<EventType, NotificationType> other)`  
  _public_
- **ctor** `deactivate()`
- **ctor** `distanceSquaredTo(x, y, z)`
- **ctor** `for(int i = 0; i < messages.length; i++)`
- **ctor** `for(int i = 0; i < other.messageSlots.length; i++)`
- **ctor** `get(type)`
- **ctor** `getMessageSlot(type, notification)`
- **method** `EventMessage getMessageSlot(EventType type, @Nonnull NotificationType notification)`  
  _public_
- **method** `NPCMessage[] getMessageSlots()`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getTarget()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **method** `boolean hasMatchingMessage(int messageIndex, @Nonnull Vector3d parentPosition, double range)`  
  _public_
- **method** `void initialise(Map<EventType, Int2IntMap> setIndices, @Nonnull Int2DoubleMap messageRanges, int count)`  
  _public_
- **method** `Ref<EntityStore> pollMessage(int messageIndex)`  
  _public_
- **method** `void postMessage(EventType type, @Nonnull NotificationType notification, @Nonnull Ref<EntityStore> parent, @Nonnull Store<EntityStore> store)`  
  _public_

