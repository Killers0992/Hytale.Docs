# server/core/modules/interaction/interaction/config/client/PickBlockInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/PickBlockInteraction.java`

## Types

### class `PickBlockInteraction`

```java
public class PickBlockInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `BuilderCodec<PickBlockInteraction> CODEC`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Interaction generatePacket()`  
  _protected_
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **method** `void interactWithBlock(@NonNullDecl World world, @NonNullDecl CommandBuffer<EntityStore> commandBuffer, @NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NullableDecl ItemStack itemInHand, @NonNullDecl Vector3i targetBlock, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `PickBlockInteraction()`
- **method** `void simulateInteractWithBlock(@NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NullableDecl ItemStack itemInHand, @NonNullDecl World world, @NonNullDecl Vector3i targetBlock)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

