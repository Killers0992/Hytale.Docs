# server/spawning/controllers/SpawnController.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/controllers/SpawnController.java`

## Types

### class `SpawnController`

```java
abstract class SpawnController extends SpawnJob> /* */
```

#### Fields

- `List<T> activeJobs`  
  _final_
- `int actualNPCs`  
  _protected_
- `int baseMaxActiveJobs`  
  _final_
- `boolean debugSpawnFrozen`  
  _protected_
- `double expectedNPCs`  
  _protected_
- `ArrayDeque<T> idleJobs`  
  _final_
- `boolean unspawnable`  
  _protected_
- `World world`  
  _protected_

#### Methods / Constructors

- **method** `void addIdleJob(@Nonnull T job)`  
  _public_
- **method** `T createRandomSpawnJob(ComponentAccessor<EntityStore> paramComponentAccessor)`  
  _abstract_
- **ctor** `get(index)`
- **method** `int getActiveJobCount()`  
  _public_
- **method** `List<T> getActiveJobs()`  
  _public_
- **method** `int getActualNPCs()`  
  _public_
- **method** `double getExpectedNPCs()`  
  _public_
- **ctor** `getMaxActiveJobs()`
- **method** `int getMaxActiveJobs()`  
  _public_
- **method** `T getSpawnJob(int index)`  
  _public_
- **method** `World getWorld()`  
  _public_
- **method** `boolean isDebugSpawnFrozen()`  
  _public_
- **method** `boolean isUnspawnable()`  
  _public_
- **method** `new ObjectArrayList()`
- **ctor** `push(job)`
- **ctor** `size()`
- **method** `public SpawnController(World world)`

