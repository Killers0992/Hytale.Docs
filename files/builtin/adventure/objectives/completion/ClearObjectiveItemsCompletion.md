# builtin/adventure/objectives/completion/ClearObjectiveItemsCompletion.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/completion/ClearObjectiveItemsCompletion.java`

## Types

### class `ClearObjectiveItemsCompletion`

```java
public class ClearObjectiveItemsCompletion extends ObjectiveCompletion
```

#### Fields

- `Entity entity`
- `short i`
- `CombinedItemContainer inventory`
- `ItemStack itemStack`
- `UUID savedObjectiveUuid`

#### Methods / Constructors

- **method** `public ClearObjectiveItemsCompletion(@Nonnull ObjectiveCompletionAsset asset)`
- **ctor** `for(i = 0; i < inventory.getCapacity()`
- **method** `ClearObjectiveItemsCompletionAsset getAsset()`  
  _public_
- **ctor** `getAsset()`
- **ctor** `getCombinedHotbarFirst()`
- **ctor** `getEntity(participantReference, componentAccessor)`
- **ctor** `getFromMetadataOrNull(StartObjectiveInteraction.OBJECTIVE_UUID)`
- **ctor** `getItemStack(i)`
- **method** `void handle(@Nonnull Objective objective, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(itemStack != null)`
- **ctor** `removeItemStackFromSlot(i)`
- **ctor** `super(asset)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

