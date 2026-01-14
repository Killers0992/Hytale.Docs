# builtin/adventure/objectives/events/TreasureChestOpeningEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/events/TreasureChestOpeningEvent.java`

## Types

### class `TreasureChestOpeningEvent`

```java
public class TreasureChestOpeningEvent implements IEvent<String> /* */
```

#### Fields

- `UUID chestUUID`  
  _final_
- `UUID objectiveUUID`  
  _final_
- `Ref<EntityStore> playerRef`  
  _final_
- `Store<EntityStore> store`  
  _final_

#### Methods / Constructors

- **method** `UUID getChestUUID()`  
  _public_
- **method** `UUID getObjectiveUUID()`  
  _public_
- **method** `Ref<EntityStore> getPlayerRef()`  
  _public_
- **method** `Store<EntityStore> getStore()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public TreasureChestOpeningEvent(@Nonnull UUID objectiveUUID, @Nonnull UUID chestUUID, @Nonnull Ref<EntityStore> playerRef, @Nonnull Store<EntityStore> store)`

