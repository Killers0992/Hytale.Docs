# server/npc/movement/steeringforces/SteeringForceWithGroup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/steeringforces/SteeringForceWithGroup.java`

## Types

### class `SteeringForceWithGroup`

```java
abstract class SteeringForceWithGroup implements SteeringForce /* */
```

#### Fields

- `Vector3d componentSelector`  
  _protected_
- `Vector3d selfPosition`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `void add(@Nonnull Ref<EntityStore> paramRef, @Nonnull CommandBuffer<EntityStore> paramCommandBuffer)`  
  _abstract_
- **method** `boolean compute(Steering output)`  
  _public_
- **method** `void reset()`  
  _abstract_
- **method** `void setComponentSelector(Vector3d componentSelector)`  
  _public_
- **method** `void setSelf(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `new Vector3d()`

