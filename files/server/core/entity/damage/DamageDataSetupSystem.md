# server/core/entity/damage/DamageDataSetupSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/damage/DamageDataSetupSystem.java`

## Types

### class `DamageDataSetupSystem`

```java
public class DamageDataSetupSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `DamageDataComponent> damageDataComponentType`

#### Methods / Constructors

- **method** `public DamageDataSetupSystem(@Nonnull ComponentType<EntityStore, DamageDataComponent> damageDataComponentType)`
- **ctor** `ensureComponent(this.damageDataComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

