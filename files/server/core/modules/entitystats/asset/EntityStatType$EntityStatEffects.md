# server/core/modules/entitystats/asset/EntityStatType$EntityStatEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/asset/EntityStatType$EntityStatEffects.java`

## Types

### class `EntityStatEffects`

```java
public class EntityStatEffects implements NetworkSerializable<EntityStatEffects> /* */
```

#### Fields

- `BuilderCodec<EntityStatEffects> CODEC`  
  _final_
- `int i`
- `String interactions`  
  _private_
- `EntityStatEffects packet`
- `return packet`
- `ModelParticle[] particles`  
  _private_
- `String soundEventId`  
  _private_
- `String soundEventId`
- `int soundEventIndex`  
  _private_
- `boolean triggerAtZero`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public EntityStatEffects(@Nullable String soundEventId, ModelParticle[] particles, String interactions)`
- **method** `protected EntityStatEffects()`
- **method** `new EntityStatEffects()`
- **ctor** `for(int i = 0; i < this.particles.length; i++)`
- **ctor** `getIndex(soundEventId)`
- **ctor** `getIndex(soundEventId)`
- **method** `String getInteractions()`  
  _public_
- **method** `ModelParticle[] getParticles()`  
  _public_
- **method** `String getSoundEventId()`  
  _public_
- **method** `int getSoundEventIndex()`  
  _public_
- **ctor** `if(this.particles != null && this.particles.length > 0)`
- **method** `EntityStatEffects toPacket()`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_
- **method** `boolean triggerAtZero()`  
  _public_

