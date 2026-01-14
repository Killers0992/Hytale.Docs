# server/core/modules/interaction/interaction/config/server/OpenItemStackContainerInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/OpenItemStackContainerInteraction.java`

## Types

### class `OpenItemStackContainerInteraction`

```java
public class OpenItemStackContainerInteraction extends SimpleInstantInteraction
```

#### Fields

- `BuilderCodec<OpenItemStackContainerInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `ItemStackContainerConfig config`
- `ItemStack heldItem`
- `byte heldItemSlot`
- `ItemContainer itemContainer`
- `ItemStack itemStack`
- `ItemStackItemContainer itemStackItemContainer`
- `PageManager pageManager`
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getHeldItem()`
- **ctor** `getHeldItemSlot()`
- **ctor** `getItemStackContainerConfig()`
- **ctor** `getPageManager()`
- **ctor** `getStore()`

