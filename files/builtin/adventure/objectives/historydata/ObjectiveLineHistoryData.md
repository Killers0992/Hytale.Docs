# builtin/adventure/objectives/historydata/ObjectiveLineHistoryData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/historydata/ObjectiveLineHistoryData.java`

## Types

### class `ObjectiveLineHistoryData`

```java
final class ObjectiveLineHistoryData extends CommonObjectiveHistoryData
```

#### Fields

- `ObjectiveHistoryData[] arrayOfObjectiveHistoryData`
- `byte b`
- `BuilderCodec<ObjectiveLineHistoryData> CODEC`  
  _final_
- `int i`
- `< i`
- `String[] nextObjectiveLineIds`  
  _private_
- `ObjectiveLineHistoryData> object2ObjectOpenHashMap`
- `ObjectiveHistoryData[] objectiveHistoryDataArray`  
  _private_
- `ObjectiveHistoryData savedObjectiveHistoryData`
- `boolean updated`

#### Methods / Constructors

- **method** `void addObjectiveHistoryData(@Nonnull ObjectiveHistoryData objectiveHistoryData)`  
  _public_
- **ctor** `addObjectiveHistoryData(latestObjectiveHistoryData)`
- **ctor** `build()`
- **method** `ObjectiveLineHistoryData> cloneForPlayers(@Nonnull Set<UUID> playerUUIDs)`
- **method** `void completed(UUID playerUUID, @Nonnull ObjectiveLineHistoryData objectiveLineHistoryData)`  
  _public_
- **ctor** `completed()`
- **ctor** `completed(playerUUID, latestObjectiveHistoryData)`
- **ctor** `for(ObjectiveHistoryData objectiveHistoryData : this.objectiveHistoryDataArray)`
- **ctor** `for(UUID playerUUID : playerUUIDs)`
- **ctor** `for(ObjectiveHistoryData latestObjectiveHistoryData : objectiveLineHistoryData.objectiveHistoryDataArray)`
- **ctor** `for(arrayOfObjectiveHistoryData = this.objectiveHistoryDataArray, i = arrayOfObjectiveHistoryData.length, b = 0; b < i;)`
- **method** `String[] getNextObjectiveLineIds()`  
  _public_
- **method** `ObjectiveHistoryData[] getObjectiveHistoryDataArray()`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **method** `public ObjectiveLineHistoryData(String id, String category, String[] nextObjectiveLineIds)`
- **method** `private ObjectiveLineHistoryData()`
- **ctor** `super(id, category)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

