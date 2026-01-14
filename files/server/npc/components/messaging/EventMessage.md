# server/npc/components/messaging/EventMessage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/components/messaging/EventMessage.java`

## Types

### class `EventMessage`

```java
public class EventMessage extends NPCMessage
```

#### Fields

- `double maxRangeSquared`  
  _final_
- `Vector3d position`  
  _final_
- `boolean sameFlock`  
  _private_

#### Methods / Constructors

- **method** `void activate(double x, double y, double z, Ref<EntityStore> target, double age)`  
  _public_
- **ctor** `activate(target, age)`
- **ctor** `assign(position)`
- **ctor** `assign(x, y, z)`
- **method** `EventMessage clone()`  
  _public_
- **method** `public EventMessage(double maxRange)`
- **method** `private EventMessage(@Nonnull Vector3d position, double maxRangeSquared, boolean sameFlock)`
- **method** `new EventMessage(this.position, this.maxRangeSquared, this.sameFlock)`
- **method** `double getMaxRangeSquared()`  
  _public_
- **method** `Vector3d getPosition()`  
  _public_
- **method** `boolean isSameFlock()`  
  _public_
- **method** `void setSameFlock(boolean sameFlock)`  
  _public_
- **method** `new Vector3d()`

