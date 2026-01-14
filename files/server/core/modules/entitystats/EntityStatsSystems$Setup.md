# server/core/modules/entitystats/EntityStatsSystems$Setup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/EntityStatsSystems$Setup.java`

## Types

### class `Setup`

```java
public class Setup extends HolderSystem<EntityStore> /* */
```

#### Fields

- `EntityStatMap> componentType`
- `EntityStatMap stats`

#### Methods / Constructors

- **ctor** `ensureAndGetComponent(this.componentType)`
- **ctor** `getComponent(this.componentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(stats == null)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public Setup(ComponentType<EntityStore, EntityStatMap> componentType)`
- **ctor** `update()`

