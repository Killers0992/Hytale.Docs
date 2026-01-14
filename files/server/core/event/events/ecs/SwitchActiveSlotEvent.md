# server/core/event/events/ecs/SwitchActiveSlotEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/ecs/SwitchActiveSlotEvent.java`

## Types

### class `SwitchActiveSlotEvent`

```java
public class SwitchActiveSlotEvent extends CancellableEcsEvent /* */
```

#### Fields

- `int inventorySectionId`  
  _final_
- `byte newSlot`  
  _private_
- `int previousSlot`  
  _final_
- `boolean serverRequest`  
  _final_

#### Methods / Constructors

- **method** `int getInventorySectionId()`  
  _public_
- **method** `byte getNewSlot()`  
  _public_
- **method** `int getPreviousSlot()`  
  _public_
- **method** `boolean isClientRequest()`  
  _public_
- **method** `boolean isServerRequest()`  
  _public_
- **method** `void setNewSlot(byte newSlot)`  
  _public_
- **method** `public SwitchActiveSlotEvent(int inventorySectionId, int previousSlot, byte newSlot, boolean serverRequest)`

