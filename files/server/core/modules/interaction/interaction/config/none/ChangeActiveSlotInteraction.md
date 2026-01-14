# server/core/modules/interaction/interaction/config/none/ChangeActiveSlotInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/ChangeActiveSlotInteraction.java`

## Types

### class `ChangeActiveSlotInteraction`

```java
public class ChangeActiveSlotInteraction extends Interaction /* */
```

#### Fields

- `Runnable action`
- `BuilderCodec<ChangeActiveSlotInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `ChangeActiveSlotInteraction DEFAULT_INTERACTION`  
  _final_
- `RootInteraction DEFAULT_ROOT`  
  _final_
- `Entity entity`
- `return false`
- `InteractionContext forkContext`
- `String forkInteractions`
- `InteractionManager interactionManager`
- `LivingEntity livingEntity`
- `DynamicMetaStore<InteractionContext> metaStore`
- `com.hypixel.hytale.protocol.ChangeActiveSlotInteraction p`
- `MetaKey<Runnable> PLACE_MOVED_ITEM`  
  _final_
- `Ref<EntityStore> ref`
- `byte slot`
- `int targetSlot`  
  _protected_
- `return true`
- `int UNSET_INT`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `byteValue()`
- **method** `new ChangeActiveSlotInteraction("*Change_Active_Slot")`
- **method** `private ChangeActiveSlotInteraction(@Nonnull String id)`
- **ctor** `ChangeActiveSlotInteraction()`
- **method** `public ChangeActiveSlotInteraction()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getInteractionManager()`
- **ctor** `getMetaStore()`
- **ctor** `getRootInteractionId(InteractionType.SwapTo)`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(!firstRun)`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(this.targetSlot == Integer.MIN_VALUE)`
- **ctor** `if(action != null)`
- **ctor** `if(forkInteractions != null)`
- **ctor** `if(this.targetSlot != Integer.MIN_VALUE)`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `registerMetaObject(i -> null)`
- **ctor** `removeMetaObject(PLACE_MOVED_ITEM)`
- **ctor** `run()`
- **ctor** `setActiveHotbarSlot(slot)`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `super(id)`
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `boolean walk(@Nonnull Collector collector, @Nonnull InteractionContext context)`  
  _public_

