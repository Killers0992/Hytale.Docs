# server/core/modules/entity/damage/Damage$Source.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/Damage$Source.java`

## Types

### interface `Source`

```java
public interface Source
```

#### Fields

- `String causeId`
- `DamageCause damageCauseAsset`
- `Message damageCauseMessage`

#### Methods / Constructors

- **ctor** `getAsset(info.damageCauseIndex)`
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _default_
- **ctor** `param("damageSource", damageCauseMessage)`
- **ctor** `translation("server.general.damageCauses." + causeId)`

