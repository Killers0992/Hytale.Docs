# server/core/modules/projectile/config/ProjectileConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/projectile/config/ProjectileConfig.java`

## Types

### class `ProjectileConfig`

```java
public class ProjectileConfig implements JsonAssetWithMap<String, DefaultAssetMap<String, ProjectileConfig>>, NetworkSerializable<ProjectileConfig>, BallisticData /* */
```

#### Fields

- `ProjectileConfig>> ASSET_STORE`
- `return ASSET_STORE`
- `ProjectileConfig> CODEC`
- `ProjectileConfig config`
- `return config`
- `AssetExtraInfo.Data data`  
  _protected_
- `Model generatedModel`  
  _protected_
- `String id`  
  _protected_
- `String> interactions`
- `double launchForce`  
  _protected_
- `String launchLocalSoundEventId`  
  _protected_
- `int launchLocalSoundEventIndex`  
  _protected_
- `String launchWorldSoundEventId`  
  _protected_
- `int launchWorldSoundEventIndex`  
  _protected_
- `String model`  
  _protected_
- `ModelAsset modelAsset`
- `Vector3d offset`
- `return offset`
- `PhysicsConfig physicsConfig`  
  _protected_
- `String projectileSoundEventId`  
  _protected_
- `int projectileSoundEventIndex`  
  _protected_
- `Vector3f spawnOffset`  
  _protected_
- `Direction spawnRotationOffset`  
  _protected_
- `return true`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `createUnitScaleModel(modelAsset)`
- **method** `new Direction(0.0F, 0.0F, 0.0F)`
- **ctor** `emptyMap()`
- **ctor** `getAsset(this.model)`
- **method** `ProjectileConfig> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ProjectileConfig>> getAssetStore()`
- **ctor** `getAssetStore(ProjectileConfig.class)`
- **method** `Vector3d getCalculatedOffset(float pitch, float yaw)`  
  _public_
- **method** `double getDepthShot()`  
  _public_
- **method** `double getGravity()`  
  _public_
- **ctor** `getGravity()`
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(this.launchWorldSoundEventId)`
- **ctor** `getIndex(this.launchLocalSoundEventId)`
- **ctor** `getIndex(this.projectileSoundEventId)`
- **method** `String> getInteractions()`
- **method** `double getLaunchForce()`  
  _public_
- **method** `int getLaunchWorldSoundEventIndex()`  
  _public_
- **method** `Model getModel()`  
  _public_
- **method** `double getMuzzleVelocity()`  
  _public_
- **method** `PhysicsConfig getPhysicsConfig()`  
  _public_
- **method** `int getProjectileSoundEventIndex()`  
  _public_
- **method** `Vector3f getSpawnOffset()`  
  _public_
- **method** `Direction getSpawnRotationOffset()`  
  _public_
- **method** `double getVerticalCenterShot()`  
  _public_
- **ctor** `if(this.launchWorldSoundEventId != null)`
- **ctor** `if(this.launchLocalSoundEventId != null)`
- **ctor** `if(this.projectileSoundEventId != null)`
- **method** `boolean isPitchAdjustShot()`  
  _public_
- **method** `void processConfig()`  
  _protected_
- **method** `new ProjectileConfig()`
- **ctor** `rotateX(pitch)`
- **ctor** `rotateY(yaw)`
- **method** `ProjectileConfig toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `new Vector3d(this.spawnOffset.x, this.spawnOffset.y, this.spawnOffset.z)`
- **method** `new Vector3f(0.0F, 0.0F, 0.0F)`

