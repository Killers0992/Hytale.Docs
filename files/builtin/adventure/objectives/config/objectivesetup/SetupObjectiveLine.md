# builtin/adventure/objectives/config/objectivesetup/SetupObjectiveLine.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/objectivesetup/SetupObjectiveLine.java`

## Types

### class `SetupObjectiveLine`

```java
public class SetupObjectiveLine extends ObjectiveTypeSetup /* */
```

#### Fields

- `BuilderCodec<SetupObjectiveLine> CODEC`  
  _final_
- `ObjectiveLineAsset objectiveLineAsset`
- `String objectiveLineId`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getAsset(this.objectiveLineId)`
- **method** `String getObjectiveIdToStart()`  
  _public_
- **method** `Objective setup(@Nonnull Set<UUID> playerUUIDs, @Nonnull UUID worldUUID, @Nullable UUID markerUUID, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `startObjectiveLine(store, this.objectiveLineId, playerUUIDs, worldUUID, markerUUID)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

