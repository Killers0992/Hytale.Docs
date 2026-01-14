# server/core/modules/interaction/interaction/config/InteractionConfiguration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/InteractionConfiguration.java`

## Types

### class `InteractionConfiguration`

```java
public class InteractionConfiguration implements NetworkSerializable<InteractionConfiguration>
```

#### Fields

- `boolean allEntities`  
  _protected_
- `BuilderCodec<InteractionConfiguration> CODEC`  
  _final_
- `boolean debugOutlines`  
  _protected_
- `InteractionConfiguration DEFAULT`  
  _final_
- `Object2FloatMap<GameMode> DEFAULT_USE_DISTANCE`  
  _final_
- `InteractionConfiguration DEFAULT_WEAPON`  
  _final_
- `boolean displayOutlines`  
  _protected_
- `InteractionConfiguration packet`
- `return packet`
- `InteractionPriority> packetPriorities`
- `InteractionPriority> priorities`
- `InteractionPriority priority`
- `Object2FloatMap<GameMode> useDistance`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get(interactionType)`
- **ctor** `getPriority(slot)`
- **method** `int getPriorityFor(InteractionType interactionType, PrioritySlot slot)`  
  _public_
- **method** `new InteractionConfiguration()`
- **method** `new InteractionConfiguration(false)`
- **method** `public InteractionConfiguration(boolean displayOutlines)`
- **method** `new InteractionConfiguration()`
- **method** `public InteractionConfiguration()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `InteractionConfiguration toPacket()`  
  _public_

