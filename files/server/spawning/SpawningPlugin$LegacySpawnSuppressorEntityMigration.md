# server/spawning/SpawningPlugin$LegacySpawnSuppressorEntityMigration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/SpawningPlugin$LegacySpawnSuppressorEntityMigration.java`

## Types

### class `LegacySpawnSuppressorEntityMigration`

```java
public class LegacySpawnSuppressorEntityMigration extends EntityModule.MigrationSystem /* */
```

#### Fields

- `Archetype<EntityStore> archetype`
- `Model.ModelReference modelReference`
- `Nameplate> nameplateComponentType`
- `PersistentModel> persistentModelComponentType`
- `Query<EntityStore> query`  
  _final_
- `BsonDocument spawnSuppressor`
- `BsonDocument> unknownComponents`
- `UnknownComponents<EntityStore>> unknownComponentsComponentType`
- `UUIDComponent> uuidComponentType`

#### Methods / Constructors

- **ctor** `firstSet()`
- **ctor** `get()`
- **ctor** `getArchetype()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getUnknownComponents()`
- **ctor** `getUnknownComponentType()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `remove("SpawnSuppressor")`

