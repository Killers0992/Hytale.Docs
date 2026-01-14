# server/core/modules/entity/item/ItemSystems$EnsureRequiredComponents.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/item/ItemSystems$EnsureRequiredComponents.java`

## Types

### class `EnsureRequiredComponents`

```java
public class EnsureRequiredComponents extends HolderSystem<EntityStore> /* */
```

#### Fields

- `ItemComponent> ITEM_COMPONENT_TYPE`
- `ItemComponent itemComponent`
- `ColorLight itemDynamicLight`

#### Methods / Constructors

- **ctor** `computeDynamicLight()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

