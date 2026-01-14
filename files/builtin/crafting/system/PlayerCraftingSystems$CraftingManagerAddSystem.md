# builtin/crafting/system/PlayerCraftingSystems$CraftingManagerAddSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/system/PlayerCraftingSystems$CraftingManagerAddSystem.java`

## Types

### class `CraftingManagerAddSystem`

```java
public class CraftingManagerAddSystem extends HolderSystem<EntityStore>
```

#### Fields

- `CraftingManager craftingManager`
- `CraftingManager> craftingManagerComponentType`
- `Player player`
- `Player player`
- `Player> playerComponentType`
- `Ref<EntityStore> ref`
- `World world`

#### Methods / Constructors

- **method** `public CraftingManagerAddSystem(ComponentType<EntityStore, CraftingManager> craftingManagerComponentType)`
- **ctor** `ensureComponent(this.craftingManagerComponentType)`
- **ctor** `getComponent(this.craftingManagerComponentType)`
- **ctor** `getComponent(this.playerComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getWorld()`
- **ctor** `if(player == null)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `saveConfig(world, holder)`
- **method** `new UnsupportedOperationException("Cannot have null player component during crafting system creation")`

