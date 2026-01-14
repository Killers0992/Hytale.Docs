# builtin/adventure/objectives/config/taskcondition/SoloInventoryCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/taskcondition/SoloInventoryCondition.java`

## Types

### class `SoloInventoryCondition`

```java
public class SoloInventoryCondition extends TaskConditionAsset /* */
```

#### Fields

- `BlockTagOrItemIdField blockTypeOrTagTask`  
  _protected_
- `BuilderCodec<SoloInventoryCondition> CODEC`  
  _final_
- `boolean consumeOnCompletion`  
  _protected_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `boolean holdInHand`  
  _protected_
- `Inventory inventory`
- `ItemStack itemInHand`
- `Player playerComponent`
- `Player playerComponent`
- `int quantity`  
  _protected_
- `int result`
- `return result`
- `SoloInventoryCondition that`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void consumeCondition(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> ref, Set<UUID> objectivePlayers)`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `BlockTagOrItemIdField getBlockTypeOrTagTask()`  
  _public_
- **ctor** `getInventory()`
- **ctor** `getItemInHand()`
- **method** `int getQuantity()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.holdInHand)`
- **ctor** `if(this.consumeOnCompletion)`
- **method** `boolean isConditionFulfilled(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> ref, Set<UUID> objectivePlayers)`  
  _public_
- **method** `boolean isConsumeOnCompletion()`  
  _public_
- **method** `boolean isHoldInHand()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

