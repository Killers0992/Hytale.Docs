# builtin/portals/systems/curse/CurseItemDropsSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/systems/curse/CurseItemDropsSystem.java`

## Types

### class `CurseItemDropsSystem`

```java
public class CurseItemDropsSystem extends RefSystem<EntityStore>
```

#### Fields

- `AdventureMetadata adventureMeta`
- `ItemStack cursed`
- `Set<String> cursedItemsInWorld`
- `ItemComponent itemComponent`
- `String itemId`
- `ItemStack itemStack`
- `PortalWorld portalWorld`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getCursedItems()`
- **ctor** `getFromMetadataOrDefault("Adventure", AdventureMetadata.CODEC)`
- **ctor** `getItemStack()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `setCursed(true)`
- **ctor** `setItemStack(cursed)`
- **ctor** `toString()`
- **ctor** `withMetadata(AdventureMetadata.KEYED_CODEC, adventureMeta)`

