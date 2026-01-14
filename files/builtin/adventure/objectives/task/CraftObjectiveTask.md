# builtin/adventure/objectives/task/CraftObjectiveTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/task/CraftObjectiveTask.java`

## Types

### class `CraftObjectiveTask`

```java
public class CraftObjectiveTask extends CountObjectiveTask
```

#### Fields

- `BuilderCodec<CraftObjectiveTask> CODEC`  
  _final_
- `String desiredItemId`
- `boolean isOutput`
- `CraftingRecipe recipe`
- `Ref<EntityStore> ref`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CraftObjectiveTask(@Nonnull CraftObjectiveTaskAsset asset, int taskSetIndex, int taskIndex)`
- **method** `protected CraftObjectiveTask()`
- **method** `CraftObjectiveTaskAsset getAsset()`  
  _public_
- **ctor** `getAsset()`
- **ctor** `getCraftedRecipe()`
- **ctor** `getItemId()`
- **ctor** `getPlayerRef()`
- **ctor** `if(!isOutput)`
- **method** `TransactionRecord[] setup0(@Nonnull Objective objective, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `wrap(this.eventRegistry)`

