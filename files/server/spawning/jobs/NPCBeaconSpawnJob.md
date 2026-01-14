# server/spawning/jobs/NPCBeaconSpawnJob.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/jobs/NPCBeaconSpawnJob.java`

## Types

### class `NPCBeaconSpawnJob`

```java
public class NPCBeaconSpawnJob extends SpawnJob /* */
```

#### Fields

- `FlockAsset flockAsset`  
  _private_
- `int flockSize`  
  _private_
- `return null`
- `Ref<EntityStore> player`  
  _private_
- `Builder<Role> role`
- `int roleIndex`  
  _protected_
- `int spawnsThisRound`  
  _private_
- `return true`

#### Methods / Constructors

- **method** `void beginProbing(@Nonnull PlayerRef targetPlayer, int spawnsThisRound, int roleIndex, @Nullable FlockAsset flockDefinition)`  
  _public_
- **ctor** `beginProbing()`
- **method** `boolean budgetAvailable()`  
  _public_
- **method** `FlockAsset getFlockAsset()`  
  _public_
- **method** `int getFlockSize()`  
  _public_
- **ctor** `getName(this.roleIndex)`
- **method** `Ref<EntityStore> getPlayer()`  
  _public_
- **ctor** `getReference()`
- **method** `int getRoleIndex()`  
  _public_
- **method** `ISpawnableWithModel getSpawnable()`  
  _public_
- **method** `String getSpawnableName()`  
  _public_
- **method** `int getSpawnsThisRound()`  
  _public_
- **ctor** `isValid()`
- **method** `void reset()`  
  _public_
- **ctor** `reset()`
- **method** `boolean shouldTerminate()`  
  _public_
- **ctor** `tryGetCachedValidRole(this.roleIndex)`

