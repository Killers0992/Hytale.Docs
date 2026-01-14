# builtin/adventure/camera/interaction/CameraShakeInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/interaction/CameraShakeInteraction.java`

## Types

### class `CameraShakeInteraction`

```java
public class CameraShakeInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `CameraEffect cameraShakeEffect`
- `BuilderCodec<CameraShakeInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `String effectId`  
  _protected_
- `int effectIndex`  
  _protected_
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getAsset(this.effectIndex)`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getIndex(cameraShakeInteraction.effectId)`
- **method** `String toString()`  
  _public_

