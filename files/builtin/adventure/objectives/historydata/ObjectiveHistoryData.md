# builtin/adventure/objectives/historydata/ObjectiveHistoryData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/historydata/ObjectiveHistoryData.java`

## Types

### class `ObjectiveHistoryData`

```java
final class ObjectiveHistoryData extends CommonObjectiveHistoryData
```

#### Fields

- `BuilderCodec<ObjectiveHistoryData> CODEC`  
  _final_
- `List<ObjectiveRewardHistoryData> lastRewards`
- `List<ObjectiveRewardHistoryData> playerRewards`
- `ObjectiveRewardHistoryData[] rewards`  
  _protected_
- `List<ObjectiveRewardHistoryData>> rewardsPerPlayer`

#### Methods / Constructors

- **ctor** `add(objectiveRewardHistoryData)`
- **method** `void addRewardForPlayerUUID(UUID playerUUID, ObjectiveRewardHistoryData objectiveRewardHistoryData)`  
  _public_
- **ctor** `build()`
- **method** `ObjectiveHistoryData cloneForPlayer(UUID playerUUID)`  
  _public_
- **method** `void completed(UUID playerUUID, @Nonnull ObjectiveHistoryData objectiveHistoryData)`  
  _public_
- **ctor** `completed()`
- **ctor** `get(playerUUID)`
- **ctor** `get(playerUUID)`
- **method** `ObjectiveRewardHistoryData[] getRewards()`  
  _public_
- **method** `public ObjectiveHistoryData(String id, String category)`
- **method** `public ObjectiveHistoryData(String id, String category, ObjectiveRewardHistoryData[] rewards)`
- **method** `new ObjectiveHistoryData(this.id, this.category)`
- **method** `protected ObjectiveHistoryData()`
- **ctor** `super(id, category)`
- **ctor** `super(id, category)`
- **ctor** `toArray(x$0 -> new ObjectiveRewardHistoryData[x$0])`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

