# builtin/portals/resources/PortalWorld.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/resources/PortalWorld.java`

## Types

### class `PortalWorld`

```java
public class PortalWorld implements Resource<EntityStore>
```

#### Fields

- `int breachSeconds`
- `PortalWorld clone`
- `return clone`
- `Set<UUID> diedInWorld`  
  _private_
- `GameplayConfig gameplayConfig`
- `boolean hasBreach`
- `return null`
- `PortalDef portalDef`
- `PortalGameplayConfig portalGameplayConfig`
- `return portalGameplayConfig`
- `String portalTypeId`  
  _private_
- `double remainingSeconds`
- `Set<UUID> seesUi`  
  _private_
- `Transform spawnPoint`  
  _private_
- `PortalGameplayConfig storedGameplayConfig`  
  _private_
- `int timeLimitSeconds`  
  _private_
- `Ref<EntityStore> voidEventRef`  
  _private_
- `PortalRemovalCondition worldRemovalCondition`  
  _private_

#### Methods / Constructors

- **method** `Resource<EntityStore> clone()`  
  _public_
- **method** `UpdatePortal createFullPacket(World world)`  
  _public_
- **method** `PortalState createStateForPacket(World world)`  
  _private_
- **method** `UpdatePortal createUpdatePacket(World world)`  
  _public_
- **method** `boolean exists()`  
  _public_
- **ctor** `get(PortalGameplayConfig.class)`
- **ctor** `getAsset(this.portalTypeId)`
- **method** `Set<UUID> getDiedInWorld()`  
  _public_
- **ctor** `getDurationSeconds()`
- **ctor** `getDurationSeconds()`
- **method** `double getElapsedSeconds(World world)`  
  _public_
- **ctor** `getElapsedSeconds(world)`
- **method** `PortalGameplayConfig getGameplayConfig()`  
  _public_
- **ctor** `getGameplayConfig()`
- **ctor** `getId()`
- **ctor** `getPortalResourceType()`
- **method** `PortalType getPortalType()`  
  _public_
- **method** `double getRemainingSeconds(World world)`  
  _public_
- **ctor** `getRemainingSeconds(world)`
- **ctor** `getRemainingSeconds(world)`
- **method** `PortalWorld> getResourceType()`
- **method** `Set<UUID> getSeesUi()`  
  _public_
- **method** `Transform getSpawnPoint()`  
  _public_
- **method** `int getTimeLimitSeconds()`  
  _public_
- **ctor** `getVoidEvent()`
- **method** `VoidEventConfig getVoidEventConfig()`  
  _public_
- **method** `Ref<EntityStore> getVoidEventRef()`  
  _public_
- **ctor** `if(portalGameplayConfig != null)`
- **ctor** `if(hasBreach)`
- **method** `void init(PortalType portalType, int timeLimitSeconds, PortalRemovalCondition removalCondition, PortalGameplayConfig gameplayConfig)`  
  _public_
- **method** `boolean isVoidEventActive()`  
  _public_
- **ctor** `isVoidInvasionEnabled()`
- **method** `new PortalWorld()`
- **method** `void setRemainingSeconds(World world, double seconds)`  
  _public_
- **ctor** `setRemainingSeconds(world, seconds)`
- **method** `void setSpawnPoint(Transform spawnPoint)`  
  _public_
- **method** `void setVoidEventRef(Ref<EntityStore> voidEventRef)`  
  _public_

