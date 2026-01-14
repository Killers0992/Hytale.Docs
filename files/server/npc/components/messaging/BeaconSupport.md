# server/npc/components/messaging/BeaconSupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/components/messaging/BeaconSupport.java`

## Types

### class `BeaconSupport`

```java
public class BeaconSupport extends MessageSupport implements Component<EntityStore>
```

#### Fields

- `NPCMessage beacon`
- `BeaconSupport beaconSupport`
- `return beaconSupport`
- `int i`
- `int i`
- `Int2ObjectMap<String> indicesToMessages`  
  _private_
- `Object2IntMap<String> messageIndices`  
  _private_
- `NPCMessage[] messages`
- `NPCMessage[] messageSlots`  
  _private_
- `int slot`

#### Methods / Constructors

- **ctor** `activate(target, age)`
- **method** `new BeaconSupport()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `clone()`
- **ctor** `deactivate()`
- **ctor** `for(int i = 0; i < messages.length; i++)`
- **ctor** `for(int i = 0; i < beaconSupport.messageSlots.length; i++)`
- **ctor** `get(messageIndex)`
- **ctor** `getBeaconSupportComponentType()`
- **method** `BeaconSupport> getComponentType()`
- **ctor** `getInt(message)`
- **method** `NPCMessage[] getMessageSlots()`  
  _public_
- **method** `String getMessageTextForIndex(int messageIndex)`  
  _public_
- **ctor** `getTarget()`
- **ctor** `getTarget()`
- **method** `void initialise(@Nonnull Object2IntMap<String> messageIndices)`  
  _public_
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new NPCMessage()`
- **method** `Ref<EntityStore> peekMessage(int messageIndex)`  
  _public_
- **method** `Ref<EntityStore> pollMessage(int messageIndex)`  
  _public_
- **method** `void postMessage(String message, Ref<EntityStore> target, double age)`  
  _public_

