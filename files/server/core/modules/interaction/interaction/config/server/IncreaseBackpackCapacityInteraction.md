# server/core/modules/interaction/interaction/config/server/IncreaseBackpackCapacityInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/IncreaseBackpackCapacityInteraction.java`

## Types

### class `IncreaseBackpackCapacityInteraction`

```java
public class IncreaseBackpackCapacityInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `short capacity`  
  _private_
- `BuilderCodec<IncreaseBackpackCapacityInteraction> CODEC`  
  _final_
- `Inventory inventory`
- `short newBackpackCapacity`
- `Player playerComponent`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getEntity()`
- **ctor** `getInventory()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(playerComponent == null)`
- **ctor** `resizeBackpack(newBackpackCapacity, null)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

