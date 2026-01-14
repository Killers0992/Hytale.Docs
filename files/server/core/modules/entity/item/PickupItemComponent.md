# server/core/modules/entity/item/PickupItemComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/item/PickupItemComponent.java`

## Types

### class `PickupItemComponent`

```java
public class PickupItemComponent implements Component<EntityStore> /* */
```

#### Fields

- `BuilderCodec<PickupItemComponent> CODEC`  
  _final_
- `boolean finished`  
  _private_
- `float lifeTime`  
  _private_
- `float originalLifeTime`  
  _private_
- `float PICKUP_TRAVEL_TIME_DEFAULT`  
  _final_
- `Vector3d startPosition`  
  _private_
- `Ref<EntityStore> targetRef`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `PickupItemComponent clone()`  
  _public_
- **method** `void decreaseLifetime(float amount)`  
  _public_
- **method** `PickupItemComponent> getComponentType()`
- **method** `float getLifeTime()`  
  _public_
- **method** `float getOriginalLifeTime()`  
  _public_
- **ctor** `getPickupItemComponentType()`
- **method** `Vector3d getStartPosition()`  
  _public_
- **method** `Ref<EntityStore> getTargetRef()`  
  _public_
- **method** `boolean hasFinished()`  
  _public_
- **method** `public PickupItemComponent(@Nonnull Ref<EntityStore> targetRef, @Nonnull Vector3d startPosition)`
- **method** `public PickupItemComponent(@Nonnull Ref<EntityStore> targetRef, @Nonnull Vector3d startPosition, float lifeTime)`
- **method** `public PickupItemComponent(@Nonnull PickupItemComponent pickupItemComponent)`
- **method** `new PickupItemComponent(this)`
- **method** `public PickupItemComponent()`
- **method** `void setFinished(boolean finished)`  
  _public_
- **method** `void setInitialLifeTime(float lifeTimeS)`  
  _public_
- **ctor** `this(targetRef, startPosition, 0.15F)`

