# server/core/entity/ItemUtils.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/ItemUtils.java`

## Types

### class `ItemUtils`

```java
public class ItemUtils
```

#### Fields

- `Vector3d direction`
- `LivingEntity entity`
- `InteractivelyPickupItemEvent event`
- `DropItemEvent.Drop event`
- `HeadRotation headRotationComponent`
- `Item item`
- `ItemComponent itemComponent`
- `ItemContainer itemContainer`
- `Holder<EntityStore> itemEntityHolder`
- `ItemStack itemStackClone`
- `Model model`
- `ModelComponent modelComponent`
- `return null`
- `return null`
- `return null`
- `Holder<EntityStore> pickupItemHolder`
- `Player playerComponent`
- `PlayerSettings playerSettingsComponent`
- `int quantity`
- `ItemStack remainder`
- `Vector3f rotation`
- `Vector3d throwPosition`
- `ItemStackTransaction transaction`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `add(throwDirection)`
- **ctor** `addEntity(pickupItemHolder, AddReason.SPAWN)`
- **ctor** `addEntity(itemEntityHolder, AddReason.SPAWN)`
- **ctor** `addItemStack(itemStack)`
- **ctor** `clone()`
- **ctor** `defaults()`
- **ctor** `Drop(itemStack, throwSpeed)`
- **ctor** `dropItem(ref, itemStack, componentAccessor)`
- **ctor** `dropItem(ref, remainder, componentAccessor)`
- **method** `Ref<EntityStore> dropItem(@Nonnull Ref<EntityStore> ref, @Nonnull ItemStack itemStack, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `generatePickedUpItem(itemStackClone, origin, componentAccessor, ref)`
- **ctor** `generatePickedUpItem(itemStack, origin, componentAccessor, ref)`
- **ctor** `getContainerForItemPickup(item, playerSettingsComponent)`
- **ctor** `getEntity(ref, componentAccessor)`
- **ctor** `getItem()`
- **ctor** `getItemStack()`
- **ctor** `getModel()`
- **ctor** `getQuantity()`
- **ctor** `getRemainder()`
- **ctor** `getRotation()`
- **ctor** `getThrowSpeed()`
- **ctor** `if(playerComponent != null)`
- **ctor** `if(quantity > 0)`
- **ctor** `if(origin != null)`
- **ctor** `if(origin != null)`
- **ctor** `if(pickupItemHolder != null)`
- **method** `void interactivelyPickupItem(@Nonnull Ref<EntityStore> ref, @Nonnull ItemStack itemStack, @Nullable Vector3d origin, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `new InteractivelyPickupItemEvent(itemStack)`
- **ctor** `notifyPickupItem(ref, itemStackClone, null, componentAccessor)`
- **ctor** `notifyPickupItem(ref, itemStack, null, componentAccessor)`
- **ctor** `setPickupDelay(1.5F)`
- **method** `Ref<EntityStore> throwItem(@Nonnull Ref<EntityStore> ref, @Nonnull ItemStack itemStack, float throwSpeed, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `return throwItem(ref, componentAccessor, itemStack, direction, throwSpeed)`
- **method** `Ref<EntityStore> throwItem(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> store, @Nonnull ItemStack itemStack, @Nonnull Vector3d throwDirection, float throwSpeed)`  
  _static_
- **method** `return throwItem(ref, itemStack, 1.0F, componentAccessor)`
- **ctor** `withQuantity(quantity)`

