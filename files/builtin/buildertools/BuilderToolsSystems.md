# builtin/buildertools/BuilderToolsSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/BuilderToolsSystems.java`

## Types

### class `BuilderToolsSystems`

```java
public class BuilderToolsSystems
```

#### Fields

- `String[] builderToolItems`
- `BuilderToolItemReferenceAsset> builderTools`
- `ObjectArrayList<ItemStack> objectArrayList`
- `Player> PLAYER_COMPONENT_TYPE`
- `Player playerComponent`
- `Inventory playerInventory`
- `ItemContainer playerTools`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `for(String builderToolItem : builderToolItems)`
- **ctor** `getAssetMap()`
- **ctor** `getComponent(PLAYER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getInventory()`
- **ctor** `getItems()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getTools()`
- **method** `new IllegalArgumentException("Could not add items to the Tools container")`
- **method** `new ObjectArrayList()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `EnsureBuilderTools`

```java
static class EnsureBuilderTools extends HolderSystem<EntityStore>
```

#### Fields

- `String[] builderToolItems`
- `BuilderToolItemReferenceAsset> builderTools`
- `ObjectArrayList<ItemStack> objectArrayList`
- `Player> PLAYER_COMPONENT_TYPE`
- `Player playerComponent`
- `Inventory playerInventory`
- `ItemContainer playerTools`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `for(String builderToolItem : builderToolItems)`
- **ctor** `getAssetMap()`
- **ctor** `getComponent(PLAYER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getInventory()`
- **ctor** `getItems()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getTools()`
- **method** `new IllegalArgumentException("Could not add items to the Tools container")`
- **method** `new ObjectArrayList()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

