# server/spawning/managers/SpawnManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/managers/SpawnManager.java`

## Types

### class `SpawnManager`

```java
abstract class SpawnManager extends SpawnWrapper<U>, U extends NPCSpawn> /* */
```

#### Fields

- `Int2ObjectMap.Entry<T> entry`
- `int index`
- `NPCSpawn nPCSpawn`
- `return null`
- `ObjectIterator<Int2ObjectMap.Entry<T>> objectIterator`
- `int spawnConfigIndex`
- `SpawnWrapper spawnWrapper`
- `SpawnWrapper spawnWrapper`
- `Int2ObjectMap<T> spawnWrapperCache`  
  _final_
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `return true`
- `StampedLock wrapperLock`  
  _final_
- `Object2IntMap<String> wrapperNameMap`  
  _final_

#### Methods / Constructors

- **method** `boolean addSpawnWrapper(@Nonnull T spawnWrapper)`  
  _public_
- **ctor** `get(spawnConfigIndex)`
- **ctor** `getInt(key)`
- **ctor** `getSpawn()`
- **ctor** `getSpawnIndex()`
- **method** `T getSpawnWrapper(int spawnConfigIndex)`  
  _public_
- **ctor** `getValue()`
- **ctor** `hasNext()`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `iterator()`
- **ctor** `next()`
- **method** `new Object2IntOpenHashMap()`
- **method** `void onNPCLoaded(String name, @Nonnull IntSet changeSet)`  
  _public_
- **method** `void onNPCSpawnRemoved(String key)`  
  _public_
- **ctor** `put(spawnConfigIndex, spawnWrapper)`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `remove(spawnConfigurationIndex)`
- **method** `T removeSpawnWrapper(int spawnConfigurationIndex)`  
  _public_
- **ctor** `removeSpawnWrapper(index)`
- **method** `new StampedLock()`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `untrackNPCs(index)`
- **method** `void untrackNPCs(int index)`  
  _protected_
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

