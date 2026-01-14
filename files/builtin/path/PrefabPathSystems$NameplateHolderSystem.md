# builtin/path/PrefabPathSystems$NameplateHolderSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/PrefabPathSystems$NameplateHolderSystem.java`

## Types

### class `NameplateHolderSystem`

```java
public class NameplateHolderSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `String displayName`
- `DisplayNameComponent displayNameComponent`
- `String legacyDisplayName`
- `Message legacyDisplayNameMessage`
- `Nameplate nameplateComponent`
- `PatrolPathMarkerEntity patrolPathMarkerComponent`

#### Methods / Constructors

- **method** `new DisplayNameComponent(legacyDisplayNameMessage)`
- **ctor** `getLegacyDisplayName()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(displayNameComponent == null)`
- **method** `void onEntityAdd(@NonNullDecl Holder<EntityStore> holder, @NonNullDecl AddReason reason, @NonNullDecl Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@NonNullDecl Holder<EntityStore> holder, @NonNullDecl RemoveReason reason, @NonNullDecl Store<EntityStore> store)`  
  _public_
- **ctor** `raw(displayName)`

