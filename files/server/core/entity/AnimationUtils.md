# server/core/entity/AnimationUtils.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/AnimationUtils.java`

## Types

### class `AnimationUtils`

```java
public class AnimationUtils
```

#### Fields

- `PlayAnimation animationPacket`
- `PlayAnimation animationPacket`
- `String itemAnimationsId`
- `Model model`
- `ModelComponent modelComponent`
- `NetworkId networkIdComponent`
- `NetworkId networkIdComponent`

#### Methods / Constructors

- **ctor** `getModel()`
- **ctor** `if(modelComponent != null)`
- **ctor** `if(sendToSelf)`
- **ctor** `if(sendToSelf)`
- **method** `void playAnimation(@Nonnull Ref<EntityStore> ref, @Nonnull AnimationSlot animationSlot, @Nullable String animationId, boolean sendToSelf, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playAnimation(ref, animationSlot, null, animationId, sendToSelf, componentAccessor)`
- **method** `void playAnimation(@Nonnull Ref<EntityStore> ref, @Nonnull AnimationSlot animationSlot, @Nullable String itemAnimationsId, @Nullable String animationId, boolean sendToSelf, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void playAnimation(@Nonnull Ref<EntityStore> ref, @Nonnull AnimationSlot animationSlot, @Nonnull String itemAnimationsId, @Nonnull String animationId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playAnimation(ref, animationSlot, itemAnimationsId, animationId, false, componentAccessor)`
- **method** `void playAnimation(@Nonnull Ref<EntityStore> ref, @Nonnull AnimationSlot animationSlot, @Nullable ItemPlayerAnimations itemAnimations, @Nonnull String animationId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playAnimation(ref, animationSlot, itemAnimationsId, animationId, false, componentAccessor)`
- **method** `void playAnimation(@Nonnull Ref<EntityStore> ref, @Nonnull AnimationSlot animationSlot, @Nullable String animationId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playAnimation(ref, animationSlot, animationId, false, componentAccessor)`
- **method** `void stopAnimation(@Nonnull Ref<EntityStore> ref, @Nonnull AnimationSlot animationSlot, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `stopAnimation(ref, animationSlot, false, componentAccessor)`
- **method** `void stopAnimation(@Nonnull Ref<EntityStore> ref, @Nonnull AnimationSlot animationSlot, boolean sendToSelf, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_

