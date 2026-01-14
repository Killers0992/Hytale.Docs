# server/core/entity/entities/player/data/PlayerConfigData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/data/PlayerConfigData.java`

## Types

### class `PlayerConfigData`

```java
final class PlayerConfigData
```

#### Fields

- `Set<UUID> activeObjectiveUUIDs`  
  _private_
- `int blockIdVersion`  
  _private_
- `String> blockMigration`
- `BlockMigration> blockMigrationMap`
- `BuilderCodec<PlayerConfigData> CODEC`  
  _final_
- `Set<UUID> discoveredInstances`  
  _private_
- `Set<String> discoveredZones`  
  _private_
- `AtomicBoolean hasChanged`  
  _transient_
- `Iterator<String> iterator`
- `Set<String> keySet`
- `Set<String> knownRecipes`
- `Set<String> knownRecipes`  
  _private_
- `Vector3d lastSavedPosition`  
  _final_
- `Vector3f lastSavedRotation`  
  _final_
- `BlockMigration migration`
- `Set<String> oldKnownRecipes`
- `PlayerWorldData> perWorldData`
- `String preset`  
  _private_
- `Object2IntMap<String> reputationData`  
  _private_
- `Set<UUID> unmodifiableActiveObjectiveUUIDs`  
  _private_
- `Set<UUID> unmodifiableDiscoveredInstances`  
  _private_
- `Set<String> unmodifiableDiscoveredZones`  
  _private_
- `Set<String> unmodifiableKnownRecipes`  
  _private_
- `PlayerWorldData> unmodifiablePerWorldData`
- `Object2IntMap<String> unmodifiableReputationData`  
  _private_
- `int v`
- `String world`  
  _private_
- `String worldName`

#### Methods / Constructors

- **ctor** `addAll(activeObjectiveUUIDs)`
- **ctor** `andThen(migration::getMigration)`
- **method** `new AtomicBoolean()`
- **ctor** `build()`
- **method** `void cleanup(@Nonnull Universe universe)`  
  _public_
- **ctor** `clear()`
- **method** `boolean consumeHasChanged()`  
  _public_
- **ctor** `for(Iterator<String> iterator = keySet.iterator()`
- **method** `Set<UUID> getActiveObjectiveUUIDs()`  
  _public_
- **ctor** `getAndSet(false)`
- **ctor** `getAssetMap()`
- **ctor** `getBlockIdVersion()`
- **method** `int getBlockIdVersion()`  
  _public_
- **method** `Set<UUID> getDiscoveredInstances()`  
  _public_
- **method** `Set<String> getDiscoveredZones()`  
  _public_
- **ctor** `getKnownRecipes()`
- **method** `Set<String> getKnownRecipes()`  
  _public_
- **method** `PlayerWorldData> getPerWorldData()`
- **method** `PlayerWorldData getPerWorldData(@Nonnull String worldName)`  
  _public_
- **method** `String getPreset()`  
  _public_
- **method** `Object2IntMap<String> getReputationData()`  
  _public_
- **method** `String getWorld()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(blockMigration == null)`
- **ctor** `if(blockMigration != null)`
- **ctor** `keySet()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **method** `void markChanged()`  
  _public_
- **ctor** `newKeySet()`
- **ctor** `next()`
- **method** `new Object2IntOpenHashMap()`
- **ctor** `remove()`
- **ctor** `requireNonNull(migration)`
- **ctor** `requireNonNull(migration)`
- **ctor** `set(true)`
- **method** `void setActiveObjectiveUUIDs(@Nonnull Set<UUID> activeObjectiveUUIDs)`  
  _public_
- **ctor** `setBlockIdVersion(v)`
- **method** `void setBlockIdVersion(int blockIdVersion)`  
  _public_
- **method** `void setDiscoveredInstances(@Nonnull Set<UUID> discoveredInstances)`  
  _public_
- **method** `void setDiscoveredZones(@Nonnull Set<String> discoveredZones)`  
  _public_
- **ctor** `setKnownRecipes(knownRecipes)`
- **method** `void setKnownRecipes(@Nonnull Set<String> knownRecipes)`  
  _public_
- **method** `void setPerWorldData(@Nonnull Map<String, PlayerWorldData> perWorldData)`  
  _public_
- **ctor** `setPlayerConfigData(data)`
- **method** `void setPreset(@Nonnull String preset)`  
  _public_
- **method** `void setReputationData(@Nonnull Object2IntMap<String> reputationData)`  
  _public_
- **method** `void setWorld(@Nonnull String world)`  
  _public_
- **ctor** `unmodifiable(reputationData)`
- **ctor** `unmodifiable(this.reputationData)`
- **ctor** `unmodifiable(reputationData)`
- **ctor** `unmodifiableMap(perWorldData)`
- **ctor** `unmodifiableMap(this.perWorldData)`
- **ctor** `unmodifiableMap(perWorldData)`
- **ctor** `unmodifiableSet(playerConfigData.knownRecipes)`
- **ctor** `unmodifiableSet(playerConfigData.discoveredZones)`
- **ctor** `unmodifiableSet(playerConfigData.discoveredInstances)`
- **ctor** `unmodifiableSet(this.knownRecipes)`
- **ctor** `unmodifiableSet(this.discoveredZones)`
- **ctor** `unmodifiableSet(this.discoveredInstances)`
- **ctor** `unmodifiableSet(this.activeObjectiveUUIDs)`
- **ctor** `unmodifiableSet(knownRecipes)`
- **ctor** `unmodifiableSet(discoveredZones)`
- **ctor** `unmodifiableSet(discoveredInstances)`
- **method** `new Vector3d()`
- **method** `new Vector3f()`
- **ctor** `while(migration != null)`

