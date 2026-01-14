# builtin/mounts/interactions/MountInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/interactions/MountInteraction.java`

## Types

### class `MountInteraction`

```java
public class MountInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `Vector3f attachmentOffset`  
  _private_
- `BuilderCodec<MountInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `MountController controller`  
  _private_
- `MountedComponent mounted`
- `MountedByComponent mountedBy`
- `Ref<EntityStore> self`
- `Ref<EntityStore> target`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getTargetEntity()`
- **ctor** `if(target == null)`
- **ctor** `if(mounted != null)`
- **method** `new Vector3f(0.0F, 0.0F, 0.0F)`

