# server/core/asset/type/item/config/ItemEntityConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemEntityConfig.java`

## Types

### class `ItemEntityConfig`

```java
public class ItemEntityConfig implements NetworkSerializable<ItemEntityConfig>
```

#### Fields

- `BuilderCodec<ItemEntityConfig> CODEC`  
  _final_
- `ItemEntityConfig DEFAULT`  
  _final_
- `ItemEntityConfig DEFAULT_BLOCK`  
  _final_
- `String DEFAULT_PARTICLE_SYSTEM_ID`  
  _final_
- `ItemEntityConfig packet`
- `return packet`
- `Color particleColor`  
  _protected_
- `String particleSystemId`  
  _protected_
- `PhysicsValues physicsValues`  
  _protected_
- `float pickupRadius`  
  _protected_
- `boolean showItemParticles`  
  _protected_
- `Float ttl`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `PhysicsValues getPhysicsValues()`  
  _public_
- **method** `float getPickupRadius()`  
  _public_
- **method** `Float getTtl()`  
  _public_
- **method** `new ItemEntityConfig("Item", null, true)`
- **method** `new ItemEntityConfig(null, null, true)`
- **method** `public ItemEntityConfig(String particleSystemId, Color particleColor, boolean showItemParticles)`
- **method** `new ItemEntityConfig()`
- **method** `public ItemEntityConfig()`
- **method** `new PhysicsValues(5.0D, 0.5D, false)`
- **method** `ItemEntityConfig toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

