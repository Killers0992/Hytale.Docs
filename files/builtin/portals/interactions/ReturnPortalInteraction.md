# builtin/portals/interactions/ReturnPortalInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/interactions/ReturnPortalInteraction.java`

## Types

### class `ReturnPortalInteraction`

```java
public class ReturnPortalInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `BuilderCodec<ReturnPortalInteraction> CODEC`  
  _final_
- `long elapsedNanosInWorld`
- `Message MESSAGE_PORTALS_ATTUNING_TO_WORLD`  
  _final_
- `Message MESSAGE_PORTALS_DEVICE_NOT_IN_PORTAL_WORLD`  
  _final_
- `Duration MINIMUM_TIME_IN_WORLD`  
  _final_
- `Player playerComponent`
- `PortalWorld portalWorld`
- `Ref<EntityStore> ref`
- `Duration WARNING_TIME`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getEntity()`
- **ctor** `getSinceLastSpawnNanos()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(playerComponent == null)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `ofSeconds(15L)`
- **ctor** `ofSeconds(4L)`
- **ctor** `sendMessage(MESSAGE_PORTALS_ATTUNING_TO_WORLD)`
- **ctor** `sendMessage(MESSAGE_PORTALS_DEVICE_NOT_IN_PORTAL_WORLD)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **ctor** `translation("server.portals.attuningToWorld")`
- **ctor** `translation("server.portals.device.notInPortalWorld")`

