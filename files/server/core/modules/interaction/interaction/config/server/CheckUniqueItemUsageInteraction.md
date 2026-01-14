# server/core/modules/interaction/interaction/config/server/CheckUniqueItemUsageInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/CheckUniqueItemUsageInteraction.java`

## Types

### class `CheckUniqueItemUsageInteraction`

```java
public class CheckUniqueItemUsageInteraction extends SimpleInstantInteraction
```

#### Fields

- `BuilderCodec<CheckUniqueItemUsageInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `UniqueItemUsagesComponent uniqueItemUsagesComponent`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(playerRefComponent == null)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

