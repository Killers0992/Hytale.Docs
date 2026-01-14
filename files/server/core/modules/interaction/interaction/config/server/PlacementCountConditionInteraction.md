# server/core/modules/interaction/interaction/config/server/PlacementCountConditionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/PlacementCountConditionInteraction.java`

## Types

### class `PlacementCountConditionInteraction`

```java
public class PlacementCountConditionInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `int blockCount`
- `String blockType`  
  _private_
- `BuilderCodec<PlacementCountConditionInteraction> CODEC`  
  _final_
- `BlockCounter counter`
- `boolean lessThan`  
  _private_
- `int value`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getBlockPlacementCount(this.blockType)`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(this.lessThan)`
- **ctor** `if(blockCount < this.value)`
- **method** `else if(blockCount > this.value)`

