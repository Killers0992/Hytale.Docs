# server/core/modules/entity/system/ModelSystems$PlayerConnect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/ModelSystems$PlayerConnect.java`

## Types

### class `PlayerConnect`

```java
public class PlayerConnect extends HolderSystem<EntityStore> /* */
```

#### Fields

- `ModelAsset> assetMap`
- `Model defaultModel`
- `ModelAsset defaultModelAsset`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Model model`
- `ModelAsset modelAsset`
- `ModelComponent> modelComponentType`
- `Player player`
- `Player> playerComponentType`
- `String preset`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **ctor** `createUnitScaleModel(modelAsset)`
- **ctor** `createUnitScaleModel(defaultModelAsset)`
- **ctor** `getAsset("Player")`
- **ctor** `getAssetMap()`
- **ctor** `getComponent(this.playerComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getPreset()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(modelAsset != null)`
- **ctor** `if(defaultModelAsset != null)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

