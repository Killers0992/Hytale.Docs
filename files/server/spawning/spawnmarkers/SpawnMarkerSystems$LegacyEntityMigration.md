# server/spawning/spawnmarkers/SpawnMarkerSystems$LegacyEntityMigration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/spawnmarkers/SpawnMarkerSystems$LegacyEntityMigration.java`

## Types

### class `LegacyEntityMigration`

```java
public class LegacyEntityMigration extends EntityModule.MigrationSystem /* */
```

#### Fields

- `SpawnMarkerEntity marker`
- `Model.ModelReference modelReference`
- `Nameplate> nameplateComponentType`
- `PersistentModel> persistentModelComponentType`
- `Query<EntityStore> query`  
  _final_
- `BsonDocument spawnMarker`
- `BsonDocument> unknownComponents`
- `UnknownComponents<EntityStore>> unknownComponentsComponentType`
- `UUIDComponent> uuidComponentType`
- `int worldgenId`

#### Methods / Constructors

- **ctor** `firstSet()`
- **ctor** `get()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getUnknownComponents()`
- **ctor** `getUnknownComponentType()`
- **ctor** `intValue()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `remove("SpawnMarker")`

