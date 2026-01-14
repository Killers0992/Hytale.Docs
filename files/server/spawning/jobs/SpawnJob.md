# server/spawning/jobs/SpawnJob.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/jobs/SpawnJob.java`

## Types

### class `SpawnJob`

```java
abstract class SpawnJob
```

#### Fields

- `int budgetUsed`  
  _protected_
- `int columnBudget`  
  _protected_
- `int jobId`  
  _final_
- `int jobIdCounter`  
  _static_
- `HytaleLogger LOGGER`  
  _final_
- `SpawningContext spawningContext`  
  _final_
- `boolean terminated`  
  _protected_

#### Methods / Constructors

- **method** `void beginProbing()`  
  _protected_
- **method** `boolean budgetAvailable()`  
  _public_
- **method** `int getBudgetUsed()`  
  _public_
- **method** `int getColumnBudget()`  
  _public_
- **method** `int getJobId()`  
  _public_
- **ctor** `getLogger()`
- **method** `ISpawnableWithModel getSpawnable()`  
  _abstract_
- **method** `String getSpawnableName()`  
  _abstract_
- **method** `SpawningContext getSpawningContext()`  
  _public_
- **method** `boolean isTerminated()`  
  _public_
- **ctor** `releaseFull()`
- **ctor** `reset()`
- **method** `void reset()`  
  _public_
- **ctor** `return(this.budgetUsed < this.columnBudget)`
- **method** `void setBudgetUsed(int budgetUsed)`  
  _public_
- **method** `void setColumnBudget(int columnBudget)`  
  _public_
- **method** `void setTerminated(boolean terminated)`  
  _public_
- **method** `boolean shouldTerminate()`  
  _abstract_
- **method** `new SpawningContext()`
- **method** `public SpawnJob()`

