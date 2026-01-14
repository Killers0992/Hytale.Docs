# server/core/asset/type/item/config/ItemAppearanceCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemAppearanceCondition.java`

## Types

### class `ItemAppearanceCondition`

```java
public class ItemAppearanceCondition implements NetworkSerializable<ItemAppearanceCondition> /* */
```

#### Fields

- `BuilderCodec<ItemAppearanceCondition> CODEC`  
  _final_
- `FloatRange condition`  
  _protected_
- `ValueType conditionValueType`  
  _protected_
- `ModelParticle[] firstPersonParticles`  
  _protected_
- `int i`
- `int i`
- `String localSoundEventId`  
  _protected_
- `int localSoundEventIndex`  
  _transient_
- `String model`  
  _protected_
- `String modelVFXId`  
  _protected_
- `ItemAppearanceCondition packet`
- `return packet`
- `ModelParticle[] particles`  
  _protected_
- `String texture`  
  _protected_
- `String worldSoundEventId`  
  _protected_
- `int worldSoundEventIndex`  
  _transient_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(int i = 0; i < this.particles.length; i++)`
- **ctor** `for(int i = 0; i < this.firstPersonParticles.length; i++)`
- **method** `FloatRange getCondition()`  
  _public_
- **method** `ValueType getConditionValueType()`  
  _public_
- **ctor** `getIndex(condition.worldSoundEventId)`
- **ctor** `getIndex(condition.localSoundEventId)`
- **method** `String getLocalSoundEventId()`  
  _public_
- **method** `int getLocalSoundEventIndex()`  
  _public_
- **method** `String getModel()`  
  _public_
- **method** `String getModelVFXId()`  
  _public_
- **method** `ModelParticle[] getParticles()`  
  _public_
- **method** `String getTexture()`  
  _public_
- **method** `String getWorldSoundEventId()`  
  _public_
- **method** `int getWorldSoundEventIndex()`  
  _public_
- **ctor** `if(this.particles != null && this.particles.length > 0)`
- **ctor** `if(this.firstPersonParticles != null && this.firstPersonParticles.length > 0)`
- **method** `new ItemAppearanceCondition()`
- **method** `ItemAppearanceCondition toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

### Enum `to`

```java
Enum to
```

#### Methods / Constructors

- **ctor** `getIndex(condition.worldSoundEventId)`
- **ctor** `getIndex(condition.localSoundEventId)`

