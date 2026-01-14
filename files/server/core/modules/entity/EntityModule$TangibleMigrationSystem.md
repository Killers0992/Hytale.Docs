# server/core/modules/entity/EntityModule$TangibleMigrationSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/EntityModule$TangibleMigrationSystem.java`

## Types

### class `TangibleMigrationSystem`

```java
public class TangibleMigrationSystem extends EntityModule.MigrationSystem /* */
```

#### Fields

- `Intangible> intangibleComponentType`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **ctor** `ensureComponent(this.intangibleComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public TangibleMigrationSystem(Query<EntityStore> query)`

