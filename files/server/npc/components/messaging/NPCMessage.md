# server/npc/components/messaging/NPCMessage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/components/messaging/NPCMessage.java`

## Types

### class `NPCMessage`

```java
public class NPCMessage
```

#### Fields

- `boolean activated`  
  _private_
- `double age`  
  _private_
- `double AGE_INFINITE`  
  _final_
- `boolean enabled`  
  _private_
- `NPCMessage message`
- `return message`
- `Ref<EntityStore> target`  
  _private_

#### Methods / Constructors

- **method** `void activate(Ref<EntityStore> target, double age)`  
  _public_
- **method** `NPCMessage clone()`  
  _public_
- **method** `void deactivate()`  
  _public_
- **method** `Ref<EntityStore> getTarget()`  
  _public_
- **method** `boolean isActivated()`  
  _public_
- **method** `boolean isEnabled()`  
  _public_
- **method** `boolean isInfinite()`  
  _public_
- **method** `new NPCMessage()`
- **ctor** `return(this.age == -1.0D)`
- **method** `void setEnabled(boolean enabled)`  
  _public_
- **method** `boolean tickAge(float dt)`  
  _public_

