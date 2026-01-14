# server/core/modules/entity/damage/Damage$EntitySource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/Damage$EntitySource.java`

## Types

### class `EntitySource`

```java
public class EntitySource implements Damage.Source /* */
```

#### Fields

- `Message damageCauseMessage`
- `Message displayName`
- `DisplayNameComponent displayNameComponent`
- `Ref<EntityStore> sourceRef`  
  _final_

#### Methods / Constructors

- **method** `public EntitySource(@Nonnull Ref<EntityStore> sourceRef)`
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getDisplayName()`
- **method** `Ref<EntityStore> getRef()`  
  _public_
- **ctor** `if(displayNameComponent != null)`
- **ctor** `if(displayName != null)`
- **ctor** `param("damageSource", damageCauseMessage)`

