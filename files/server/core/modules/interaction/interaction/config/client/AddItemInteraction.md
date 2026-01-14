# server/core/modules/interaction/interaction/config/client/AddItemInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/AddItemInteraction.java`

## Types

### class `AddItemInteraction`

```java
public class AddItemInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `BuilderCodec<AddItemInteraction> CODEC`  
  _final_
- `Entity entity`
- `String itemId`  
  _protected_
- `LivingEntity livingEntity`
- `int quantity`  
  _protected_
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getEntity()`
- **ctor** `if(entity instanceof LivingEntity)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_

