# builtin/adventure/memories/MemoriesPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/MemoriesPlugin.java`

## Types

### class `MemoriesPlugin`

```java
public class MemoriesPlugin extends JavaPlugin
```

#### Fields

- `Set<Memory>> allMemories`
- `Memory> codec`
- `BuilderCodec<MemoriesPluginConfig> CODEC`  
  _final_
- `BuilderCodec<RecordedMemories> CODEC`  
  _final_
- `Object2DoubleMap<String> collectionRadius`  
  _private_
- `Config<MemoriesPluginConfig> config`  
  _final_
- `MemoriesGameplayConfig config`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`
- `return false`
- `boolean hasInitializedMemories`  
  _private_
- `int i`
- `return instance`
- `MemoriesPlugin instance`  
  _static_
- `boolean isFeatureUnlockedByPlayer`
- `ReentrantReadWriteLock lock`  
  _final_
- `Set<Memory> memories`  
  _final_
- `int[] memoriesAmountPerLevel`
- `int[] memoriesAmountPerLevel`
- `MemoriesGameplayConfig memoriesConfig`
- `int memoriesLevel`
- `return memoriesLevel`
- `return memoriesLevel`
- `int memoriesLevel`
- `NPCMemoryProvider npcMemoryProvider`
- `Path path`
- `Player playerComponent`
- `PacketHandler playerConnection`
- `PlayerMemories playerMemoriesComponent`
- `PlayerMemories> playerMemoriesComponentType`
- `PlayerRef playerRefComponent`
- `List<MemoryProvider<?>> providers`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `RecordedMemories recordedMemories`  
  _private_
- `int recordedMemoriesCount`
- `int recordedMemoriesCount`
- `return true`

#### Methods / Constructors

- **ctor** `add(memoryProvider)`
- **ctor** `addAll(recordedMemories.memories, memories)`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void clearRecordedMemories()`  
  _public_
- **ctor** `contains(memory)`
- **ctor** `for(MemoryProvider<?> provider : this.providers)`
- **ctor** `for(MemoryProvider<?> provider : this.providers)`
- **method** `MemoriesPlugin get()`  
  _static_
- **ctor** `get()`
- **ctor** `get(gameplayConfig)`
- **ctor** `get(gameplayConfig)`
- **method** `Set<Memory>> getAllMemories()`
- **ctor** `getCodec()`
- **method** `Object2DoubleMap<String> getCollectionRadius()`  
  _public_
- **method** `MemoriesPluginConfig getConfig()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEntityStoreRegistry()`
- **ctor** `getMemoriesAmountPerLevel()`
- **ctor** `getMemoriesAmountPerLevel()`
- **method** `int getMemoriesForNextLevel(@Nonnull GameplayConfig gameplayConfig)`  
  _public_
- **method** `int getMemoriesLevel(@Nonnull GameplayConfig gameplayConfig)`  
  _public_
- **ctor** `getMemoriesLevel(gameplayConfig)`
- **ctor** `getPacketHandler()`
- **method** `PlayerMemories> getPlayerMemoriesComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Set<Memory> getRecordedMemories()`  
  _public_
- **method** `boolean hasRecordedMemory(Memory memory)`  
  _public_
- **ctor** `if(config == null)`
- **ctor** `if(memoriesConfig == null)`
- **ctor** `if(memoriesLevel >= memoriesAmountPerLevel.length)`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `public MemoriesPlugin(@Nonnull JavaPluginInit init)`
- **method** `new NPCMemoryProvider()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **ctor** `onAssetsLoad()`
- **method** `void onAssetsLoad()`  
  _private_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public PlayerAddedSystem()`
- **ctor** `put(WindowType.Memories, com.hypixel.hytale.builtin.adventure.memories.window.MemoriesWindow::new)`
- **method** `void recordAllMemories()`  
  _public_
- **method** `new RecordedMemories()`
- **method** `boolean recordPlayerMemories(@Nonnull PlayerMemories playerMemories)`  
  _public_
- **method** `new ReentrantReadWriteLock()`
- **ctor** `register("SetMemoriesCapacity", SetMemoriesCapacityInteraction.class, SetMemoriesCapacityInteraction.CODEC)`
- **ctor** `register("MemoriesCondition", MemoriesConditionInteraction.class, MemoriesConditionInteraction.CODEC)`
- **ctor** `registerComponent(PlayerMemories.class, "PlayerMemories", PlayerMemories.CODEC)`
- **method** `void registerMemoryProvider(MemoryProvider<T> memoryProvider)`
- **ctor** `resolve("memories.json")`
- **method** `new RuntimeException(e)`
- **method** `new RuntimeException(e)`
- **method** `new RuntimeException(e)`
- **method** `new RuntimeException(e)`
- **method** `new RuntimeException(e)`
- **method** `void setup()`  
  _protected_
- **method** `void shutdown()`  
  _protected_
- **ctor** `size()`
- **ctor** `size()`
- **method** `void start()`  
  _protected_
- **ctor** `super(init)`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `withConfig(MemoriesPluginConfig.CODEC)`

### class `MemoriesPluginConfig`

```java
static class MemoriesPluginConfig
```

#### Fields

- `BuilderCodec<MemoriesPluginConfig> CODEC`  
  _final_
- `Object2DoubleMap<String> collectionRadius`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Object2DoubleMap<String> getCollectionRadius()`  
  _public_

### class `RecordedMemories`

```java
static class RecordedMemories
```

#### Fields

- `BuilderCodec<RecordedMemories> CODEC`  
  _final_
- `ReentrantReadWriteLock lock`  
  _final_
- `Set<Memory> memories`  
  _final_

#### Methods / Constructors

- **ctor** `addAll(recordedMemories.memories, memories)`
- **ctor** `build()`
- **method** `new ReentrantReadWriteLock()`

### class `PlayerAddedSystem`

```java
static class PlayerAddedSystem extends RefSystem<EntityStore>
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `boolean isFeatureUnlockedByPlayer`
- `Player playerComponent`
- `PacketHandler playerConnection`
- `PlayerMemories playerMemoriesComponent`
- `PlayerRef playerRefComponent`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getPacketHandler()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public PlayerAddedSystem()`

