# server/core/modules/entity/damage/DamageModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DamageModule.java`

## Types

### class `DamageModule`

```java
public class DamageModule extends JavaPlugin
```

#### Fields

- `DeathComponent> deathComponentType`
- `DeferredCorpseRemoval> deferredCorpseRemovalComponentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`
- `SystemGroup<EntityStore> filterDamageGroup`  
  _private_
- `SystemGroup<EntityStore> gatherDamageGroup`  
  _private_
- `SystemGroup<EntityStore> inspectDamageGroup`  
  _private_
- `DamageModule instance`  
  _static_
- `return instance`
- `PluginManifest MANIFEST`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public DamageModule(@Nonnull JavaPluginInit init)`
- **method** `DamageModule get()`  
  _static_
- **method** `DeathComponent> getDeathComponentType()`
- **method** `DeferredCorpseRemoval> getDeferredCorpseRemovalComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEntityStoreRegistry()`
- **method** `SystemGroup<EntityStore> getFilterDamageGroup()`  
  _public_
- **method** `SystemGroup<EntityStore> getGatherDamageGroup()`  
  _public_
- **method** `SystemGroup<EntityStore> getInspectDamageGroup()`  
  _public_
- **ctor** `registerComponent(DeathComponent.class, "Death", DeathComponent.CODEC)`
- **ctor** `registerSystemGroup()`
- **ctor** `registerSystemGroup()`
- **ctor** `registerSystemGroup()`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **method** `new UnsupportedOperationException("not supported")`

### class `OrderGatherFilter`

```java
static class OrderGatherFilter implements ISystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_

#### Methods / Constructors

- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_

