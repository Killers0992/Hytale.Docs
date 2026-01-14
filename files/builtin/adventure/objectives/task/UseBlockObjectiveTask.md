# builtin/adventure/objectives/task/UseBlockObjectiveTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/task/UseBlockObjectiveTask.java`

## Types

### class `UseBlockObjectiveTask`

```java
public class UseBlockObjectiveTask extends CountObjectiveTask
```

#### Fields

- `String baseItem`
- `BlockType blockType`
- `BuilderCodec<UseBlockObjectiveTask> CODEC`  
  _final_
- `Ref<EntityStore> entityRef`
- `Store<EntityStore> entityStore`
- `Player playerComponent`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `build()`
- **method** `UseBlockObjectiveTaskAsset getAsset()`  
  _public_
- **ctor** `getAsset()`
- **ctor** `getId()`
- **ctor** `getRef()`
- **ctor** `getStore()`
- **ctor** `if(blockType == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `increaseTaskCompletion(store, entityRef, 1, objective)`
- **method** `TransactionRecord[] setup0(@Nonnull Objective objective, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `public UseBlockObjectiveTask(@Nonnull UseBlockObjectiveTaskAsset asset, int taskSetIndex, int taskIndex)`
- **method** `protected UseBlockObjectiveTask()`
- **ctor** `wrap(this.eventRegistry)`

