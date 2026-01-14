# server/core/modules/entity/EntityModule$HiddenFromPlayerMigrationSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/EntityModule$HiddenFromPlayerMigrationSystem.java`

## Types

### class `HiddenFromPlayerMigrationSystem`

```java
public class HiddenFromPlayerMigrationSystem extends EntityModule.MigrationSystem /* */
```

#### Fields

- `HiddenFromAdventurePlayers> hiddenFromAdventurePlayersComponentType`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **ctor** `ensureComponent(this.hiddenFromAdventurePlayersComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `public HiddenFromPlayerMigrationSystem(Query<EntityStore> query)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

