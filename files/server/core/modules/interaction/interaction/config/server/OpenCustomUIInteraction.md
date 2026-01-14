# server/core/modules/interaction/interaction/config/server/OpenCustomUIInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/OpenCustomUIInteraction.java`

## Types

### class `OpenCustomUIInteraction`

```java
public class OpenCustomUIInteraction extends SimpleInstantInteraction
```

#### Fields

- `BlockComponentChunk blockComponentChunk`
- `Ref<ChunkStore> blockEntityRef`
- `Ref<ChunkStore> blockEntityRef`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `BuilderCodec<OpenCustomUIInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `CustomPageSupplier customPageSupplier`  
  _private_
- `Holder<ChunkStore> holder`
- `int index`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `CustomUIPage page`
- `CodecMapCodec<CustomPageSupplier> PAGE_CODEC`  
  _final_
- `PageManager pageManager`
- `Player playerComponent`
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `BlockState state`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `CustomPageSupplier supplier`
- `CustomPageSupplier supplier`
- `CustomPageSupplier supplier`
- `BlockPosition targetBaseBlock`
- `BlockPosition targetBaseBlock`
- `World world`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `build()`
- **method** `new CodecMapCodec()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `get()`
- **ctor** `getBaseBlock(targetBlock)`
- **ctor** `getBaseBlock(targetBlock)`
- **ctor** `getBlockComponentChunk()`
- **ctor** `getBlockComponentEntity(targetBaseBlock.x, targetBaseBlock.y, targetBaseBlock.z)`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getEntityReference(index)`
- **ctor** `getPageManager()`
- **ctor** `getState(targetBlock.x, targetBlock.y, targetBlock.z, true)`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getTargetBlock()`
- **ctor** `getTargetBlock()`
- **ctor** `getTargetBlock()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(page != null)`
- **ctor** `if(targetBlock == null)`
- **ctor** `if(state == null)`
- **ctor** `if(createState)`
- **ctor** `if(state == null)`
- **ctor** `if(targetBlock == null)`
- **ctor** `if(chunk == null)`
- **ctor** `if(targetBlock == null)`
- **ctor** `if(chunk == null)`
- **ctor** `if(blockEntityRef == null)`
- **ctor** `indexBlockInColumn(targetBaseBlock.x, targetBaseBlock.y, targetBaseBlock.z)`
- **ctor** `openCustomPage(ref, store, page)`
- **method** `void registerBlockCustomPage(@Nonnull PluginBase plugin, Class<?> tClass, String id, @Nonnull Class<T> stateClass, @Nonnull BlockCustomPageSupplier<T> blockSupplier)`
- **ctor** `registerBlockCustomPage(plugin, tClass, id, stateClass, blockSupplier, false)`
- **method** `void registerBlockCustomPage(@Nonnull PluginBase plugin, Class<?> tClass, String id, @Nonnull Class<T> stateClass, @Nonnull BlockCustomPageSupplier<T> blockSupplier, boolean createState)`
- **method** `void registerBlockEntityCustomPage(@Nonnull PluginBase plugin, Class<?> tClass, String id, @Nonnull BlockEntityCustomPageSupplier blockSupplier)`  
  _static_
- **method** `void registerBlockEntityCustomPage(@Nonnull PluginBase plugin, Class<?> tClass, String id, @Nonnull BlockEntityCustomPageSupplier blockSupplier, Supplier<Holder<ChunkStore>> creator)`  
  _static_
- **method** `void registerCustomPageSupplier(@Nonnull PluginBase plugin, Class<?> tClass, String id, @Nonnull S supplier)`
- **ctor** `registerCustomPageSupplier(plugin, tClass, id, supplier)`
- **ctor** `registerCustomPageSupplier(plugin, tClass, id, supplier)`
- **ctor** `registerCustomPageSupplier(plugin, tClass, id, supplier)`
- **method** `void registerSimple(@Nonnull PluginBase plugin, Class<?> tClass, String id, @Nonnull Function<PlayerRef, CustomUIPage> supplier)`  
  _static_
- **ctor** `setState(targetBlock.x, targetBlock.y, targetBlock.z, state)`
- **ctor** `tryCreate(playerRef, blockEntityRef)`
- **ctor** `tryCreate(playerRef, blockEntityRef)`
- **method** `CustomUIPage tryCreate(Ref<EntityStore> param1Ref, ComponentAccessor<EntityStore> param1ComponentAccessor, PlayerRef param1PlayerRef, InteractionContext param1InteractionContext)`
- **method** `CustomUIPage tryCreate(PlayerRef param1PlayerRef, T param1T)`
- **method** `CustomUIPage tryCreate(PlayerRef param1PlayerRef, Ref<ChunkStore> param1Ref)`

### interface `CustomPageSupplier`

```java
static interface CustomPageSupplier
```

#### Methods / Constructors

- **method** `CustomUIPage tryCreate(Ref<EntityStore> param1Ref, ComponentAccessor<EntityStore> param1ComponentAccessor, PlayerRef param1PlayerRef, InteractionContext param1InteractionContext)`

### interface `BlockCustomPageSupplier`

```java
static interface BlockCustomPageSupplier extends BlockState>
```

#### Methods / Constructors

- **method** `CustomUIPage tryCreate(PlayerRef param1PlayerRef, T param1T)`

### interface `BlockEntityCustomPageSupplier`

```java
static interface BlockEntityCustomPageSupplier
```

#### Methods / Constructors

- **method** `CustomUIPage tryCreate(PlayerRef param1PlayerRef, Ref<ChunkStore> param1Ref)`

