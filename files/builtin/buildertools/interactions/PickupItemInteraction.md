# builtin/buildertools/interactions/PickupItemInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/interactions/PickupItemInteraction.java`

## Types

### class `PickupItemInteraction`

```java
public class PickupItemInteraction extends SimpleInstantInteraction
```

#### Fields

- `BuilderCodec<PickupItemInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `String DEFAULT_ID`  
  _final_
- `RootInteraction DEFAULT_ROOT`  
  _final_
- `Item item`
- `ItemComponent itemComponent`
- `ItemContainer itemContainer`
- `Vector3d itemEntityPosition`
- `ItemStack itemStack`
- `Holder<EntityStore> pickupItemHolder`
- `Holder<EntityStore> pickupItemHolder`
- `Player playerComponent`
- `PlayerSettings playerSettings`
- `int quantity`
- `Ref<EntityStore> ref`
- `ItemStack remainder`
- `Ref<EntityStore> targetRef`
- `ItemStackTransaction transaction`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addEntity(pickupItemHolder, AddReason.SPAWN)`
- **ctor** `addEntity(pickupItemHolder, AddReason.SPAWN)`
- **ctor** `addItemStack(itemStack)`
- **ctor** `build()`
- **ctor** `defaults()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _final_
- **ctor** `getCommandBuffer()`
- **ctor** `getContainerForItemPickup(item, playerSettings)`
- **ctor** `getEntity()`
- **ctor** `getItem()`
- **ctor** `getItemStack()`
- **ctor** `getPosition()`
- **ctor** `getQuantity()`
- **ctor** `getRemainder()`
- **ctor** `getTargetEntity()`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(itemComponent == null)`
- **ctor** `if(transformComponent == null)`
- **ctor** `if(quantity > 0)`
- **method** `public PickupItemInteraction(String id)`
- **method** `protected PickupItemInteraction()`
- **ctor** `removeEntity(targetRef, RemoveReason.REMOVE)`
- **method** `new RootInteraction("*PickupItem", new String[] { "*PickupItem" })`
- **ctor** `setItemStack(remainder)`
- **ctor** `setRemovedByPlayerPickup(true)`
- **ctor** `super(id)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

